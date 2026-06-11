# Research: sources/bpf-next/arch/s390/kvm/intercept.c

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/intercept.c`
Top-level SIE intercept dispatcher for KVM/s390, with handlers for instruction intercepts, program interruptions, external interrupts, partial execution, operation exceptions, protected virtualization notifications, and some special instructions like STHYI.

Important symbols/configuration:
- `kvm_s390_get_ilen()` derives instruction length from intercept metadata, including EXECUTE cases.
- Major handlers: `handle_instruction()`, `handle_prog()`, `handle_external_interrupt()`, `handle_partial_execution()`, `handle_operexc()`, `handle_stop()`, `handle_validity()`.
- Program-interruption injection path: `inject_prog_on_prog_intercept()`, `handle_itdb()`.
- MVPG partial execution fault-in: `handle_mvpg_pei()`.
- STHYI emulation: `handle_sthyi()`.
- PV notification helpers: `handle_pv_spx()`, `handle_pv_sclp()`, `handle_pv_uvc()`, `handle_pv_notification()`.
- Main dispatcher: `kvm_handle_sie_intercept()`.

Dependencies and integration role:
- Sits above nearly all other files here: calls instruction emulators, diagnose handling, guest access helpers, fault-in helpers, debug/PER logic, PV helpers, and interrupt injection functions.
- Converts raw SIE block fields into either in-kernel emulation, guest exception injection, or userspace exit (`-EOPNOTSUPP`).

Risks:
- Return-code conventions are critical: `0` retry/continue, positive guest exceptions via injection helpers, negative values for userspace or host errors.
- Program interrupt handling must avoid endless loops; the file explicitly checks new-PSW validity and operation-exception recurrence heuristics.
- PER processing is split: normal program PER handling and ifetch-postprocessing via `should_handle_per_ifetch()`.

Study notes:
- Read `kvm_handle_sie_intercept()` first to map the control flow, then dive into the individual handlers.
- `handle_prog()` is the key place where guest-visible program exceptions are reconstructed from SIE state.
- PV intercept handling is intentionally selective; some SIGP cases fall through to normal instruction handling after a PEI attempt.
