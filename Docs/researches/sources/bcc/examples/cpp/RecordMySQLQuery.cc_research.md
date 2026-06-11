# Research: sources/bcc/examples/cpp/RecordMySQLQuery.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/RecordMySQLQuery.cc`
- Purpose: uprobe example recording MySQL queries by instrumenting `mysqld`’s `alloc_query` symbol.
- Important symbols/deps: embedded BPF stores `(timestamp,pid,query)` as the hash key in `queries`; userspace attaches the mangled C++ symbol `_Z11alloc_queryP3THDPKcj`, sleeps, sorts offline table entries by timestamp, prints, and detaches.
- Integration/risk/study: symbol name and argument ABI are MySQL-build dependent; using the whole record as the hash key means duplicate identical queries at identical timestamps are the only collisions, which is acceptable for demo purposes.
