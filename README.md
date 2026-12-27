# Safety in LLM scaffolding

How does the software around a language model affect what it actually does? A model can suggest an action, but the surrounding application decides which tools are available, what needs approval and when to stop.

This is a research question at the planning stage. The repository currently contains this note and the [MIT license](LICENSE).

One starting experiment would hold the model and prompts fixed and vary a single permission rule in a simulated environment. Record the proposed action, the application's decision and the resulting state separately. That would make it possible to tell whether the model changed its behavior or the application blocked an action.
