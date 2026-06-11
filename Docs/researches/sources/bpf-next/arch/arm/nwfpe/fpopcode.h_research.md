# Research: sources/bpf-next/arch/arm/nwfpe/fpopcode.h

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/fpopcode.h`
Purpose: opcode decode header for ARM FPA11 emulation, defining masks, field extractors, instruction-class predicates, constants, and precision/transfer helpers. Important symbols: CPDT/CPDO/CPRT masks, opcode codes (`ADF_CODE`, `FIX_CODE`, etc.), condition codes, transfer/precision constants, `getFn/getFm/getFd/getRd`, and inline helpers like `getDestinationSize`. Dependencies/integration: this is the decode contract shared across the entire NWFPE implementation. Risks/study notes: comments are unusually rich and worth reading first; many semantics, including deprecated instructions, live here rather than in code.
