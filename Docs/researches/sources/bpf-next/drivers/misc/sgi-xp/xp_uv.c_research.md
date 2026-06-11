# Research: sources/bpf-next/drivers/misc/sgi-xp/xp_uv.c

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/xp_uv.c`
- Purpose: UV-specific XP backend providing GPA translation, remote memcpy/MMR read via GRU services, NASID translation, and BIOS-backed memory-protection changes.
- Important symbols/config: `xp_pa_uv()`, `xp_socket_pa_uv()`, `xp_remote_mmr_read()`, `xp_remote_memcpy_uv()`, `xp_cpu_to_nasid_uv()`, `xp_expand_memprotect_uv()`, `xp_restrict_memprotect_uv()`, `xp_init_uv()`.
- Dependencies: directly depends on GRU kernel services from `../sgi-gru/grukservices.h`, UV GPA helpers, and on x86-64 BIOS memprotect routines.
- Integration role: binds the generic XP interface to GRU-based remote memory operations on UV systems.
- Risks: remote MMR reads only support 8-byte transfers; GRU failures are collapsed to `xpGruCopyError`; code is UV/x86-specific and hard-errors unsupported builds.
- Study notes: this file is the clearest coupling point between XP/XPC and the GRU subsystem: normal remote copies use `gru_copy_gpa()`, MMR space reads use `gru_read_gpa()`.
