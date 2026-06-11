# Research: sources/bpf-next/include/linux/gnss.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/gnss.h`
Purpose: GNSS receiver device framework header exposing device lifecycle and raw read/write hooks. Key symbols/configuration: `enum gnss_type`, `struct gnss_operations`, `struct gnss_device`, registration helpers, `gnss_insert_raw()`, and simple drvdata accessors. Dependencies/integration: integrates with `cdev`, device core, kfifo-backed read buffering, wait queues, and per-open synchronization via rwsem/mutexes. Risks/study notes: the data path is split between producer insertion and userspace reads/writes; note the `disconnected` bit and separate read/write locks when studying lifetime and teardown.
