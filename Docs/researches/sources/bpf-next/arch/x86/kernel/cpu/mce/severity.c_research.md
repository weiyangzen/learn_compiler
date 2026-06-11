# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/severity.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/severity.c`
- Purpose: grades machine-check severity, especially for exception-path policy decisions, using Intel table-driven rules and AMD/Hygon logic.
- Important symbols: `severities[]`, `mce_severity()`, `mce_severity_amd()`, `mce_severity_intel()`, `error_context()`, `is_copy_from_user()`, and optional debugfs coverage file `severities-coverage`.
- Dependencies/config: uses `mca_cfg.ser`, vendor flags like `overflow_recov` and `succor`, exception fixup helpers, instruction decode/eval helpers, and `CONFIG_MEMORY_FAILURE` to decide whether AR recovery cases are meaningful.
- Integration role: `core.c` uses this to decide whether to panic, clear, log, or queue task work for a given bank/status during #MC or polling paths.
- Risks/study notes: Intel severity is first-match-wins across an ordered rule table, so ordering is semantic; AMD/Hygon path is much simpler and primarily gates on PCC, deferred, UC, overflow recovery, SUCCOR, and kernel context.
