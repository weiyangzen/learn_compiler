# Research: sources/bpf-next/arch/powerpc/kernel/epapr_paravirt.c

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/epapr_paravirt.c`
- Purpose: enables ePAPR paravirtualization by scanning the flat device tree early and patching in platform-provided hypercall instructions.
- Important symbols: globals `epapr_paravirt_enabled` and `epapr_has_idle`; `early_init_dt_scan_epapr()`, `epapr_paravirt_early_init()`, and `epapr_idle_init()`.
- Configuration/dependencies: depends on flat DT properties `hcall-instructions` and `has-idle`, text patching via `patch_instruction()`, and optional idle stub symbols on 32-bit / Book3E-64 builds.
- Integration role: patches both `epapr_hypercall_start` and, where supported, `epapr_ev_idle_start`; later `postcore_initcall()` installs `epapr_ev_idle` as `ppc_md.power_save`.
- Risks: only accepts up to four instructions and requires 4-byte alignment/length; scan callback returns `-1` on malformed property but the outer init function does not surface richer diagnostics here; idle support is compile-time restricted.
- Study notes: this is very early boot plumbing, so it uses flat-DT accessors rather than full OF device objects.
