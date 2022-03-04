Cirrus good practices :
   * Cirrus uses an extremely small screen internally which can cause problems, the most common of which is “Cirrus could not interact with x”, such as not 
   being able to press a button.

To avoid that, make sure, in your tests, to :
   * Always close the keyboard if you open it before doing anything else such as pressing a button, otherwise the keyboard may obstruct it
   * When creating activities, make sure that all the elements’ positions are relative to the screen, so that you don’t run into a case where a button or a 
      slider is completely out of cirrus’s screen, meaning it can’t interact with it. And maybe if something is on the far right of the screen and you need 
      to test it, maybe scroll to the right before that to make sure

Doing this should avoid you many instances of tests passing locally but not on Cirrus.