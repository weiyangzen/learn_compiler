# Research: sources/bcc/src/cc/usdt/usdt.cc

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/usdt/usdt.cc`
- Purpose: implements USDT probe loading, deduplication, semaphore toggling, generated argument-reader emission, and exported C API wrappers.
- Important symbols: `Location` constructor selects arch parser; `Probe::enable/disable/usdt_getarg/finalize_locations`; `Context` constructors and probe/module enumeration; C exports like `bcc_usdt_new_frompid`, `bcc_usdt_enable_probe`, `bcc_usdt_genargs`, `bcc_usdt_get_argument`.
- Dependencies/config: uses `bcc_elf_*` for probe enumeration, `bcc_procutils_each_module`, symbol helpers, tinyformat, and optional state. Generated code keys probes by `cmd_bin_path + provider + name`.
- Integration role: bridge between ELF USDT metadata and both userspace management APIs and BPF C source augmentation.
- Risks: writes to `/proc/<pid>/mem` for semaphores, so permissions and process liveness matter. Probe uniqueness logic rejects same-name probes across providers unless fully specified. Generated switch logic depends on address stability/global resolution.
