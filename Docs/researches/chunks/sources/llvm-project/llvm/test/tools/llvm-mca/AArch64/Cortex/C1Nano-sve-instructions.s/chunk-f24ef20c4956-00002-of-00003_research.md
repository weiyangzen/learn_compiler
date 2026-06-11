## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-sve-instructions.s`

This chunk is part of an LLVM `llvm-mca` regression test for AArch64 SVE instruction scheduling on the Cortex C1 Nano model. The visible content is almost entirely `FileCheck` expectations for llvm-mca output: instruction summary rows, resource names, aggregate resource pressure, and per-instruction resource pressure.

Purpose: validate that a broad SVE instruction corpus maps to expected latency/throughput/resource usage under the `C1Nano` scheduling model. The chunk covers many unsigned/saturating/vector operations, predicate operations, floating-point SVE operations, load/prefetch variants, system register accesses, and resource-pressure accounting.

Important visible symbols/configuration:
- `# CHECK-NEXT:` lines assert exact consecutive llvm-mca output.
- The checked instruction-summary columns appear to include µops, latency, reciprocal throughput, optional flags, and instruction text.
- Resource table defines C1 Nano execution units:
  - `C1NanoUnitALU0`, `C1NanoUnitALU1`
  - `C1NanoUnitB`, `C1NanoUnitDiv`
  - `C1NanoUnitLd1`, `C1NanoUnitLdSt`
  - `C1NanoUnitMAC`, `C1NanoUnitPAC`
  - `C1NanoUnitVALU0`, `C1NanoUnitVALU1`
  - `C1NanoUnitVMAC0`, `C1NanoUnitVMAC1`
  - `C1NanoUnitVMC`
- Aggregate resource pressure in this chunk is checked exactly:
  - notably high `C1NanoUnitLdSt` pressure `2425.00`
  - high vector ALU pressure on `VALU0/VALU1`
  - nonzero `VMC` pressure for long-latency/special vector operations.

Dependencies and integration role:
- Depends on LLVM’s lit/FileCheck test infrastructure and `llvm-mca`.
- Depends on AArch64 assembler parsing/disassembly for SVE syntax.
- Depends on the Cortex C1 Nano scheduling model resource names and instruction itineraries.
- Integrates as a target-specific performance-model regression test: changes in scheduling definitions, resource mappings, instruction aliases, or llvm-mca formatting can break this file.

Visible instruction coverage includes:
- Saturating/unsigned ops: `uqinc*`, `uqrshl`, `uqshl`, `uqsub`, `uqxtn*`, `usqadd`.
- Predicate/logical/control ops: `whilege`, `whilerw`, `whilewr`, `wrffr`, `and`, `brk*`, `pfirst`, `pnext`.
- Permutes/unpacks: `uzp*`, `zip*`, `uunpk*`, `compact`, `ext`.
- Integer/vector ALU and shifts: `add`, `asr`, `lsl`, `lsr`, `cnt`, `index`, `mov`, `movprfx`.
- Floating-point/vector math: `fadd`, `fdiv`, `fsqrt`, `fcmla`, `fmla`, `frecpe`, `frint*`, `fmin/max*`.
- Loads/prefetches: `ld1*`, `ldff1*`, `ldnf1*`, `ldnt1*`, `ld2/3/4*`, `ldr`, `prf*`.
- System-register access: `mrs`/`msr` for `ID_AA64ZFR0_EL1` and `ZCR_EL*`.

Risks:
- Very brittle by design: exact `CHECK-NEXT` ordering and exact decimal resource pressures mean legitimate model or formatting changes require wholesale updates.
- The file is large and mechanically generated-looking; manual edits risk desynchronizing instruction rows from resource-pressure rows.
- Alias spelling matters. For example `mov`, `movprfx`, immediate formats, predicate suffixes, and load address forms are checked in normalized output form.
- Resource-pressure totals are coupled to the full file, not just this chunk. Updating instructions outside this chunk can change aggregate numbers visible here.

Study notes:
- Read this as a schedule-model contract, not executable algorithmic code.
- The most useful comparison points are instruction families: simple vector ALU often splits `0.50/0.50` over `VALU0/VALU1`; predicate ops often use `ALU0`; loads stress `Ld1`/`LdSt`; FP multiply/complex ops often use `VMAC0/VMAC1`; div/sqrt and bit-permute-style operations may use `VMC`.
- When debugging a failure, first identify whether the mismatch is instruction text normalization, latency/throughput, or resource pressure. Those usually point to different subsystems: assembler/disassembler, scheduling class definitions, or resource mapping.
