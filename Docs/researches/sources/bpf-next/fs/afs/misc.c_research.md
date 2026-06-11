# Research: sources/bpf-next/fs/afs/misc.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/misc.c`
- Purpose: maps remote AFS/YFS/VL/RXKAD/RXGK abort codes to Linux errno and implements subsystem-specific error prioritisation.
- Important symbols/configuration: `afs_abort_to_error()` and `afs_prioritise_error()`; recognizes legacy VICE codes, VL server codes, UAE codes, Rx security failures, and protocol opcode errors.
- Dependencies: `afs_fs.h` for V* constants and `protocol_uae.h` for UAE constants; some conditionals depend on optional RXGK macros.
- Integration role: used by higher-level retry/rotation logic to normalize server aborts into local policy decisions.
- Risks: semantic collapse is intentional but lossy; multiple different remote causes map to the same errno, so callers that need richer behavior must also preserve `abort_code`.
- Study notes: pair this with `rotate.c` because rotation decisions often key off raw abort codes before or alongside normalized errno.
