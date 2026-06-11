# Research: sources/bpf-next/arch/x86/kernel/cet.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/cet.c`
- Purpose: x86 Control-flow Enforcement Technology exception handling for control-protection faults (`#CP`), covering user shadow-stack faults and kernel IBT faults.
- Important symbols/configuration: `cp_err_string()`, `do_user_cp_fault()`, `do_kernel_cp_fault()`, `ibt_clear_fred_wfe()`, `ibt_fatal`, `ibt_setup()` with `ibt=off|warn`, `DEFINE_IDTENTRY_ERRORCODE(exc_control_protection)`.
- Dependencies: MSR access (`MSR_IA32_PL3_SSP`), signal delivery, trap/IDT machinery, `show_unhandled_signals`, `X86_FEATURE_USER_SHSTK`, `X86_FEATURE_IBT`, and FRED-specific saved CS state in `pt_regs`.
- Integration role: converts user `#CP` into `SIGSEGV/SEGV_CPERR`, reports/BUGs on missing `ENDBR` in kernel mode, and preserves selftest behavior by clearing FRED WFE state after deliberate faults.
- Risks: kernel-mode IBT failures are fatal by default; subtle distinction between IDT and FRED return semantics is encoded in manual WFE clearing; logging is ratelimited only for user faults.
- Study notes: the key conceptual split is user shadow-stack enforcement versus kernel indirect-branch tracking; only `CP_ENDBR` gets special kernel recovery/warn logic.
