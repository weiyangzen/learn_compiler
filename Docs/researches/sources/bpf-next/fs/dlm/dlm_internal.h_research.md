# Research: sources/bpf-next/fs/dlm/dlm_internal.h

Source group: `group-003560-5ce17c3cb1c8`
Grouped report: `Docs/researches/groups/group-003560-5ce17c3cb1c8_research.md`

## `sources/bpf-next/fs/dlm/dlm_internal.h`
- Purpose: central internal ABI for the DLM implementation: core structs, packet formats, bit definitions, logging helpers, and inline flag accessors.
- Important symbols: `struct dlm_ls`, `struct dlm_rsb`, `struct dlm_lkb`, `struct dlm_member`, on-wire `struct dlm_header/message/rcom/opts`, lock status constants, rsb flag enum, lockspace state bits (`LSFL_*`), recovery status bits (`DLM_RS_*`), and inline flag encoders like `dlm_iflags_val()`.
- Configuration: `CONFIG_DLM_DEBUG` gates debugfs APIs; `DLM_HEADER_MAJOR/MINOR`, `DLM_VERSION_3_1/3_2`, and `DLM_HEADER_SLOTS` define protocol compatibility; `DLM_LOCKSPACE_LEN`, `DLM_RESNAME_MAXLEN`, and LVB-related constants control sizing across the subsystem.
- Dependencies: includes both Linux kernel primitives and the UAPI DLM headers; nearly every `.c` file in this subset includes it first.
- Integration role: establishes the memory and wire contracts that all higher-level logic manipulates. `lock.c` and `debug_fs.c` are essentially consumers of these struct layouts and bit conventions.
- Risks: several fields intentionally encode state oddly, especially `res_nodeid` (`-1` unset, `0` local, `>0` remote) versus `res_master_nodeid` (`0` unset, actual node otherwise). The TODO comment says this duplication should be removed, which marks it as a persistent complexity source.
- Study notes: for understanding behavior, start with the `dlm_lkb` and `dlm_rsb` comments; they explain master/process/local copies and the refcount/list model better than call sites do.
