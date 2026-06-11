# Research: sources/bpf-next/arch/alpha/kernel/srm_env.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/srm_env.c`
- Procfs module exposing SRM firmware environment variables for read/write access under `/proc/srm_environment`.
- Important symbols/config: directory names `BASE_DIR`, `NAMED_DIR`, `NUMBERED_DIR`; known-variable table `srm_named_entries`; proc handlers `srm_env_proc_show`, `srm_env_proc_write`; SRM callbacks `callback_getenv`, `callback_setenv`, `callback_save_env`.
- Dependencies/integration: only works when `alpha_using_srm` is true; uses procfs `proc_create_data` with the variable ID stored as inode private data; ties kernel/userspace to SRM callback ABI status encoding.
- Risks/study notes: writes copy at most one page and immediately persist via `callback_save_env`; SRM callback status is decoded via top bits rather than named constants; numbered view creates all IDs `0..255` regardless of whether a variable exists.
