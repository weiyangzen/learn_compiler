# Research: sources/bpf-next/include/linux/futex.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/futex.h`
Purpose: futex core header exposing task initialization, futex syscall backend entrypoints, and the internal futex key layout used for hashing private/shared futexes. Key symbols/configuration: `union futex_key`, `FUT_OFF_INODE`, `FUT_OFF_MMSHARED`, task `FUTEX_STATE_*`, `do_futex()`, and optional private-hash helpers under `CONFIG_FUTEX_PRIVATE_HASH`; whole API stubs out when `CONFIG_FUTEX` is off. Dependencies/integration: tied to `task_struct`, `mm_struct`, robust lists, PI state lists, inode/mm-backed keying, and uAPI futex op codes. Risks/study notes: comments warn that key member ordering affects `hash_futex()`, and the low offset bits encode key type; that ABI-ish internal convention is a high-risk area when studying implementation files.
