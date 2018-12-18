Using sample mod Botania:

Step 1: Create a class [`ModuleBotania`](https://github.com/whizzball1/YoureAnExpertHarry/blob/master/src/main/java/quaternary/youreanexpertharry/modules/botania/ModuleBotania.java) that extends [`AbstractModule`](https://github.com/whizzball1/YoureAnExpertHarry/blob/master/src/main/java/quaternary/youreanexpertharry/modules/AbstractModule.java).

1a: Make sure it has the variables `_methods_` and `_methodIds_` and then implement `registerMethod()` and the two abstract methods, `getMethods()` and `getMethodIds()`.

Step 2: Head to [`YoureAnExpertHarry.java`](https://github.com/whizzball1/YoureAnExpertHarry/blob/master/src/main/java/quaternary/youreanexpertharry/YoureAnExpertHarry.java), make a check in `preInit()` for the mods needed. For Botania, we need ModTweaker because that's the mod that adds Botania's ZS methods. If the check goes through, add a new instance of your module class to `modules`.

At this point, **you're done** implementing the framework for the mod. Now, once you create methods (detailed in another page, eventually), all you need to do to implement them is:

Step 3: Create the variables for your methods in the module class, just like `public static ManaInfusionMethod MANA_INFUSION`. Then, in `init()` run `registerMethod()` with a text id, an ew instance of your method, and the variable heckMethods. My code will take care of everything else. (Hopefully.)