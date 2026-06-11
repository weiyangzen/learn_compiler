# Research: sources/bpf-next/include/linux/cred.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cred.h`
Core task credential model: `struct cred`, `group_info`, refcounting helpers, prepare/commit/abort APIs, override/revert helpers, and access macros for current/task creds. It integrates capabilities, user namespaces, keys, LSM, and task lifetime rules; the biggest risks are RCU/refcount correctness, immutability expectations for committed creds, and config-dependent multiuser/key/security fields.
