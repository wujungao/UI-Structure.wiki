## ControllerA  translucence present ControllerB

#### ControllerB config code below:

    controllerB.modalPresentationStyle=UIModalPresentationOverCurrentContext;
    controllerB.modalTransitionStyle=UIModalTransitionStyleCrossDissolve;

    [controllerA presentViewController:controllerB animated:YES completion:nil];