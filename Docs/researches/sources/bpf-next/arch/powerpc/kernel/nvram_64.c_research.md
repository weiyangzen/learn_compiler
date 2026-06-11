# Research: sources/bpf-next/arch/powerpc/kernel/nvram_64.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/nvram_64.c`
- Purpose: PPC64 NVRAM partition management plus crash/oops persistence via pstore or `kmsg_dump`, including optional zlib compression.
- Important symbols/config: partition structs `nvram_header` / `nvram_partition`; public helpers `nvram_write_os_partition()`, `nvram_read_partition()`, `nvram_init_os_partition()`, `nvram_create_partition()`, `nvram_remove_partition()`, `nvram_scan_partitions()`. Crash path uses `oops_to_nvram()`, `zip_oops()`, `nvram_pstore_*()`. Key configs: `CONFIG_PPC_PSERIES`, `CONFIG_PPC_POWERNV`, `CONFIG_PSTORE`.
- Dependencies: machine hooks in `ppc_md` (`nvram_read`, `nvram_write`, `nvram_size`), RTAS/NVRAM platform code, `pstore`, `kmsg_dump`, `zlib`, linked list bookkeeping of discovered partitions.
- Integration role: discovers and edits on-device partition headers, allocates OS-specific partitions for RTAS/oops/common/firmware logs, then records panic/oops data early enough to survive catastrophic failures.
- Risks: many paths treat nonpositive backend reads/writes as fatal; partition metadata editing is in-place and checksum-sensitive; crash logging uses static state/spinlock and best-effort compression; index/size handling mixes bytes, blocks, and data-vs-header offsets.
- Study notes: study in two layers: partition table management first, then log persistence formats. The fallback from pstore backend to raw `kmsg_dump` is important for understanding why both paths exist.
