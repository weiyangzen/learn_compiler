# Research: sources/bpf-next/arch/powerpc/platforms/44x/machine_check.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/machine_check.c`
Purpose: machine-check handlers for 4xx, 440A, and optionally 47x cores, mainly logging and clearing ESR/MCSR status.
Key symbols/config: `machine_check_4xx()`, `machine_check_440A()`, `machine_check_47x()`, ESR/MCSR bit checks, `flush_instruction_cache()` on I-cache parity errors.
Dependencies/integration: invoked by low-level exception paths elsewhere in the architecture code.
Risks/study notes: handlers are diagnostic, not recovery-oriented; they clear latched status bits and often just print, so survivability depends on caller policy.
