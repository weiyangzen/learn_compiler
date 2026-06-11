# Research: sources/babeltrace/src/lib/graph/message-iterator-class.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/message-iterator-class.h`
Defines `struct bt_message_iterator_class` as a callback table plus `frozen` flag and exposes the freeze macro used by component-class code. Its role is to formalize the execution contract that `iterator.c` copies into each runtime iterator. Study note: seek and can-seek callbacks are intentionally paired in comments and usage, which explains the fallback installation of trivial “can seek” helpers in iterator creation.
