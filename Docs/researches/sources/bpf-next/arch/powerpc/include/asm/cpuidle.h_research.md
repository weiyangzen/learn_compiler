# Research: sources/bpf-next/arch/powerpc/include/asm/cpuidle.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cpuidle.h`
Purpose: POWERNV idle-state definitions, thread/core state encodings, and PSSCR validation support for stop states. It exposes both bitfield conventions and runtime state tables.
Key symbols/config: `PNV_THREAD_*`, `PNV_CORE_IDLE_*` masks, `PSSCR_HV_DEFAULT_{VAL,MASK}`, `GET_PSSCR_*`, `struct pnv_idle_states_t`, `validate_psscr_val_mask()`, `pnv_cpu_offline()`.
Integration/risk/study: Bitfield semantics here are tightly coupled to low-level idle assembly (`kernel/idle_book3s.S` per comment). PSSCR validation and old-firmware defaults are the most important behavioral notes.
