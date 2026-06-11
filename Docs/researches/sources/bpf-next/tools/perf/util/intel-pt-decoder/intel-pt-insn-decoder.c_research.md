# Research: sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-insn-decoder.c

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-insn-decoder.c`
- Purpose: x86 instruction-classifier for Intel PT, built on the kernel `insn` decoder.
- Important symbols: `intel_pt_insn_decoder()` classifies decoded instructions into `intel_pt_insn_op` and `intel_pt_insn_branch`; exported helpers are `intel_pt_get_insn()`, `arch_is_uncond_branch()`, `dump_insn()`, `intel_pt_insn_name()`, `intel_pt_insn_desc()`, and `intel_pt_insn_type()`.
- Dependencies: `arch/x86/include/asm/insn.h`, perf event/sample headers, endian handling for relative immediates.
- Integration role: supplies the PT decoder and BTS synthesizer with branch semantics, relative targets, instruction bytes, and mapping to `PERF_IP_FLAG_*`.
- Risks: x86-specific; classification covers important branch/system opcodes but deliberately treats many instructions as `OTHER`; correctness depends on kernel `insn_decode()` and special handling like `jmpabs`/REX2.
- Study notes: `intel_pt_insn_type()` is the bridge from decoded opcodes to perf branch flags; `emulated_ptwrite` exists in the struct but this file only initializes it false.
