# Research: sources/babeltrace/src/lib/graph/component-class.c

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component-class.c`
Implements refcounted component class creation/destruction, metadata storage (`name`, `description`, `help`, `plugin_name`), listener handling, freezing, and all method-setter exports for source/filter/sink classes. It depends on the shared object system and, for source/filter classes, `message-iterator-class` ownership so instantiated classes freeze and retain their iterator-class definitions. Risks/study notes: destroy listeners run in reverse order, freeze protection is mainly via dev-mode “hot” preconditions, and source/filter class destruction must release the retained iterator class exactly once.
