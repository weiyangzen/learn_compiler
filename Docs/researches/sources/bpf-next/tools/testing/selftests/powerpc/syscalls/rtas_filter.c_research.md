# Research: sources/bpf-next/tools/testing/selftests/powerpc/syscalls/rtas_filter.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/syscalls/rtas_filter.c`
Purpose: exercises the `rtas` syscall filtering logic, especially user buffer validation against the RMO region. Important symbols: endian helpers, `struct rtas_args`, `rtas_token()`, `read_kregion_bounds()`, `rtas_call()`, and test cases for permitted/prohibited RTAS calls and buffer placements. Dependencies: `/proc/device-tree/rtas`, `/proc/ppc64/rtas/rmo_buffer`, raw `__NR_rtas`, and big-/little-endian conversion. Integration role: verifies firmware call filtering policy in the kernel syscall layer. Risks/study notes: this is highly platform-specific; some calls being absent return `RTAS_UNKNOWN_OP` and are explicitly treated as skip-like success, so coverage depends on firmware capabilities.
