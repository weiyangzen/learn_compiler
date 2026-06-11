# Research: sources/babeltrace/src/lib/graph/iterator.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/iterator.h`
Defines iterator states, callback typedefs, the public/private iterator configuration, and the full `bt_message_iterator` struct including weak upstream/downstream relationships, cached message batch storage, auto-seek queue, and optional dev-mode validators. This header is the private ABI relied on by connections, components, graph configuration, and all message-iterator class callbacks. Study note: the comments explicitly distinguish owned arrays/queues from weak object references, which is essential for understanding teardown behavior in `iterator.c` and `connection.c`.
