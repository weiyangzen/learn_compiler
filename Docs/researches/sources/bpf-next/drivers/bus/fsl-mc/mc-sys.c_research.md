# Research: sources/bpf-next/drivers/bus/fsl-mc/mc-sys.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/mc-sys.c`
- Purpose: low-level portal I/O engine for sending MC commands and polling for completion, with separate preemptible vs atomic wait paths.
- Important symbols: `mc_write_command()`, `mc_read_response()`, `mc_send_command()`, `mc_cmd_hdr_read_cmdid()`, `mc_status_to_error()`, timeout constants.
- Dependencies/integration: operates directly on `struct fsl_mc_command` and mapped portal memory from `fsl_mc_io`; all higher-level MC object APIs funnel through `mc_send_command()`.
- Risks/study notes: serialization is per-portal via mutex or raw spinlock depending on `FSL_MC_IO_ATOMIC_CONTEXT_PORTAL`. Endianness handling is intentionally double-converted around MMIO helpers. Timeout and polling behavior are fixed at 15s with busy/udelay in atomic mode, so this is a latency-sensitive core path.
