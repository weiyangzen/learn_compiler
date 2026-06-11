# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16_pseudo_ops.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16_pseudo_ops.s`
- Purpose: exhaustive positive coverage for FP16 compare pseudo-op mnemonics that encode specific compare immediates.
- Important symbols/config: `_start:` then `.intel_syntax noprefix`; covers packed `...ph` and scalar `...sh` compare aliases, masked and SAE forms, memory/broadcast variants, and boundary displacements.
- Dependencies: depends on GAS alias expansion from mnemonic suffixes like `vcmpeq_oqph`, `vcmpnlt_uqsh`, etc., into the underlying compare opcode plus immediate selector.
- Integration role: protects the pseudo-op table and dialect-specific spelling logic, separate from the base `vcmpph/vcmpsh` forms already exercised in `x86-64-avx512_fp16.s`.
- Risks: focused on acceptance only; if a pseudo-op maps to the wrong immediate, detection depends on expected disassembly/object comparisons not visible here.
- Study notes: this file is effectively a complete dictionary of FP16 compare aliases and a good reference for ordered/unordered, signaling/quiet, and true/false mnemonic families.
