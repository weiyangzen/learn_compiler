# Research: sources/bpf-next/include/uapi/linux/auxvec.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/auxvec.h`
- Purpose: symbolic constants for ELF auxiliary vector entries passed on process startup.
- Important symbols/configuration: `AT_*` keys such as `AT_PHDR`, `AT_RANDOM`, `AT_HWCAP*`, `AT_EXECFN`, `AT_MINSIGSTKSZ`; includes arch-specific extras from `asm/auxvec.h`.
- Dependencies/integration: used by runtime loaders, libc, and low-level process startup tooling.
- Risks: values are part of process ABI, so redefinitions are not possible; arch-specific additions may come from `asm/auxvec.h`.
- Study notes: this is process-startup metadata, not an ioctl surface. The newer entries here are the rseq and extended HWCAP slots.
