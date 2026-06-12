# Chunk Research: chunk_8a1a0cff8dcc_0001

Source path: `sources/yasm/modules/arch/x86/gen_x86_insn.py`  
Line range: 1-7535

## Purpose

This chunk is the front and main body of Yasm's x86 instruction-table generator. It defines the Python-side data model for operands, instruction forms, instruction keywords, prefixes, GAS/NASM keyword tables, and C/gperf output helpers, then populates most of the x86/x86-64 instruction database through `add_group()`, `add_insn()`, and `add_prefix()` calls. The line range ends in the middle of the AMD SSE4a instruction section, before the final AMD XOP/FMA4, XSAVE/MOVBE/BMI/SHA/ADX/TBM/3DNow/VIA/Cyrix/prefix/output tail.

## APIs And Data Model

- `lprint(s, f=stdout, e='\n')` is a tiny output helper used for generated files and warnings.
- `cpu_lcd(cpu1, cpu2)` computes the lowest common denominator CPU/feature set for generated instruction aliases. It relies on ordered CPU and feature lists plus unordered flags like `Priv`, `Prot`, `Undoc`, and `Obs`.
- `Operand` captures one operand descriptor: `type`, `size`, relaxation allowance, destination encoding role, type modifier, and optimization tag. `__str__()` serializes it into a C initializer using `OPT_*`, `OPS_*`, `OPTM_*`, `OPA_*`, and `OPAP_*` constants.
- `GroupForm` is the core instruction-form object. It folds parser filters, CPU requirements, flags, suffix handling, operation size, default 64-bit size, legacy prefixes, VEX/XOP prefix encodings, opcode bytes, spare ModRM fields, operands, and modifier lists into a generated `x86_insn_info` initializer.
- `Insn` represents a mnemonic entry pointing to a group. It can carry parser-specific visibility, fixed suffix, instruction-level modifiers, CPU overrides, misc flags, and AVX-only behavior. `auto_cpu()` and `auto_misc_flags()` infer common requirements from matching group forms.
- `Prefix` represents prefix pseudo-instructions for gperf keyword tables.
- Global registries are `groups`, `groupnames_ordered`, `insns`, `gas_insns`, and `nasm_insns`. The public construction API in this script is `add_group()`, `add_insn()`, and `add_prefix()`.
- Output helpers in this chunk are `finalize_insns()`, `output_insns()`, `output_gas_insns()`, `output_nasm_insns()`, and `output_groups()`. The actual calls that generate `x86insns.c`, `x86insn_gas.gperf`, and `x86insn_nasm.gperf` are outside this chunk at the end of the file.

## Control Flow

Execution is top-level and data-driven. Importing or running the script initializes constants, defines classes/functions, then executes thousands of table-construction calls in source order. `add_group()` appends `GroupForm` objects to a group and records the group name in insertion order. `add_insn()` appends `Insn` objects under a mnemonic. `add_prefix()` writes immediately to parser-specific prefix maps.

The later output phase depends on all top-level construction having completed. `finalize_insns()` walks `insns`, expands GAS suffix variants, detects duplicate parser keywords, auto-infers CPU/misc flags from matching group forms, and populates `gas_insns` and `nasm_insns`. `output_groups()` deduplicates operand-list suffixes into one shared `insn_operands[]` array, assigns `all_operands_index` on every `GroupForm`, then emits one `x86_insn_info` array per unique group name.

Instruction groups use modifiers such as `Op0Add`, `Op1Add`, `Op2Add`, `SpAdd`, `PreAdd`, `Imm8`, `SetVEX`, `OpSizeR`, `AdSizeR`, and `DOpS64R` as compact directives consumed by downstream x86 encoding code. Operand `dest` values such as `EA`, `EA64`, `Spare`, `SpareVEX`, `VEX`, `EAVEX`, `JmpRel`, `JmpFar`, `Imm`, `Op0Add`, `Op1Add`, and `VEXImmSrc` encode where parsed operands feed ModRM/opcode/VEX/immediate fields.

## Instruction Coverage In This Chunk

Lines 645-2247 define general integer groups and mnemonics: empty/not64 placeholders, simple one/two/three/four-byte opcode templates, `mov` and `movabs`, sign/zero-extension moves, stack operations, exchange, port I/O, `lea`, segment loads, flag operations, arithmetic, inc/dec, mul/div/test, AAD/AAM, conversion, `imul`, and shift/rotate families.

Lines 2248-3206 define control-flow, condition, string, bit, interrupt, and protection instructions: `call`, `jmp`, GAS far call/jump forms, returns, `enter`/`leave`, conditional jumps, loop/jcxz forms, `setcc`, string operations including special handling for `cmpsd` and `movsd`, bit tests/scans, `int`/`iret`/`hlt`/`nop`, and protected-mode register/table instructions.

Lines 3207-3817 define x87 and early CPU-extension coverage: x87 constants/control, load/store, compare, arithmetic, integer x87 operations, control-word/status operations, `bswap`, `xadd`, `cmpxchg`, cache/privileged operations, `cpuid`, MSR/TSC operations, `cmpxchg8b`, sysenter/sysexit, FXSAVE/FXRSTOR, `cmovcc`, `fcmovcc`, `fcomi`, `movnti`, `clflush`, fences, and `pause`.

Lines 3818-5594 define MMX, SSE, and SSE2-heavy groups: `movd`, `movq`, packed integer operations, packed shifts, SSE scalar/packed arithmetic, conversions, compares, moves, mask moves, MXCSR load/store, extraction/insertion, SSE2 packed double/scalar double variants, VMX/SMX entries, and AVX aliases layered onto shared groups where possible.

Lines 5595-6820 define SSE3, SSSE3, SSE4.1/SSE4.2, and most AVX table entries. This includes horizontal add/sub, duplicate-loads, monitor/mwait, `lddqu`, SSSE3 packed absolute/sign/align groups, SSE4 integer/min/max/blend/dot/round/string/CRC/extract/insert groups, AVX-specific two-operand exceptions, conversion shape variants, broadcasts, insert/extract 128-bit lanes, zeroing, mask moves, permutes, and VEX-specific forms.

Lines 6821-7130 define AVX2-specific groups visible in this chunk: variable and immediate permutes, `vperm2i128`, broadcast byte/word/dword/qword forms from register or memory, vector variable shifts, mask moves, `vpblendd`, and gather forms using `MemXMMIndex`/`MemYMMIndex`.

Lines 7131-7535 define TSX, Intel FMA, AES, PCLMULQDQ, RDRAND/RDSEED, FSGSBASE, F16C conversion, and the beginning of AMD SSE4a. TSX contributes `xacquire`/`xrelease` prefixes plus `xabort`, `xbegin`, `xend`, and `xtest`. FMA generates `vfmadd*`, `vfmsub*`, `vfnmadd*`, and `vfnmsub*` families from order/precision loops. AES and CLMUL provide SSE and AVX forms. The chunk ends after the start of the `movntsd` group, before its operand list closes.

## State And Dependencies

The generator state is entirely process-local Python global state. There is no persistent state until the final output calls in the file tail. Output correctness depends on this chunk's top-level side effects being complete before `finalize_insns()` and `output_groups()` are called.

This chunk depends on downstream C-side constants and encoder semantics not defined here: CPU flags (`CPU_*`), suffix flags (`SUF_*`), misc flags (`ONLY_64`, `NOT_64`, `ONLY_AVX`, `NOT_AVX`), operand type/size constants, operand destination constants, operand transform constants, and modifier constants. The tables assume those names are accepted by Yasm's x86 parser/encoder headers.

The chunk also depends heavily on the rest of this same source file. Groups declared here are referenced by later mnemonics, and later groups/mnemonics share global registries with this chunk. Prefix definitions and the final `output_*` calls are outside the requested range.

## Risks And Edge Cases

- `cpu_lcd()` appears to compute `cpu2mincpu` from `cpu1cpus` instead of `cpu2cpus`. That can understate or overstate the inferred CPU baseline for generated aliases when group forms differ by CPU generation.
- `GroupForm.__str__()` and `Insn.__str__()` enforce compact generated struct limits: at most four modifiers and at most three CPU flags. Several comments mention groups being split because modifier capacity is exhausted; future additions can fail at generation time if they exceed those caps.
- VEX and XOP prefix construction rejects unsupported W/L values and rejects conflicting legacy prefixes. Table entries that combine `prefix`, `vex`, `xop`, and explicit `VEXL*`/`XOP*` modifiers must stay consistent with this encoding contract.
- GAS suffix expansion is subtle. `gen_suffix`, `suffixes`, `suffix`, and `req_suffix` interact with `finalize_insns()` to generate multiple keyword spellings. Parser-specific aliases such as GAS `movabs`, `loopw/l/q`, string instruction aliases, and far call/jump forms are easy to regress.
- Many forms intentionally use `relaxed=True` to permit ambiguous memory sizes or optimized encodings. Comments call out places where relaxation is disabled in 64-bit mode to avoid ambiguity.
- Operand-list deduplication in `output_groups()` relies on `Operand.__eq__()` and contiguous-list matching. Any new operand field must update equality and string serialization together or operand sharing can become incorrect.
- The chunk mixes Python 2 compatibility (`version_info`, `itervalues`) with Python 3 execution. The code mostly handles both, but generated ordering depends on sorted keys and insertion-order side arrays rather than dict ordering.
- The chunk ends mid-expression at `movntsd`; this report cannot validate that group's closing operands or subsequent `add_insn()` calls from the requested line range alone.

## Unresolved Cross-Chunk References

- The `movntsd` group started at line 7531 is incomplete in this chunk. Its remaining operand, closing call, `add_insn("movntsd", ...)`, and neighboring `movntss` definition appear immediately after the boundary.
- AMD XOP and FMA4 groups, XSAVE/XSAVEOPT, MOVBE, BMI/LZCNT, INVPCID, SHA, SMAP, ADX, TBM, 3DNow, AMD extensions, VIA PadLock, Cyrix, obsolete/undocumented instructions, and all final explicit prefixes are outside this chunk.
- `add_prefix()` entries for TSX are visible here, but the general prefix table section and REX/prefix pseudo-instructions are outside the range.
- The final output-generation calls are outside this chunk, so this chunk defines output APIs but does not itself show the script's terminal generation sequence.
- Several mnemonics in this chunk reference groups declared earlier in the same chunk but also rely on later forms or aliases outside the range for full parser behavior, especially where one group is shared by SSE/AVX/AVX2 families.
