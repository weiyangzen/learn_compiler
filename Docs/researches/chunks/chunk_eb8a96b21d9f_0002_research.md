# Chunk Research: chunk_eb8a96b21d9f_0002

Source path: `sources/yasm/modules/arch/x86/gen_x86_insn.py`
Line range: 7536-8516

## Scope

This chunk is the final data-registration slice of Yasm's x86 instruction generator. It finishes the AMD SSE4a `movntsd`/`movntss` area, defines AMD XOP and FMA4 groups, adds later Intel extension instructions, AMD/VIA/Cyrix/obsolete instruction groups, then calls `finalize_insns()`. After finalization it registers parser prefixes and emits the three generated outputs: `x86insns.c`, `x86insn_gas.gperf`, and `x86insn_nasm.gperf`.

The range is executable Python at module top level. Its main API effect is not to expose functions, but to mutate the generator's global instruction and prefix registries through `add_group()`, `add_insn()`, `add_prefix()`, and `finalize_insns()`.

## APIs And Data Defined

- `add_group()` calls append `GroupForm` instances into global `groups` and `groupnames_ordered`. This chunk defines reusable encoding groups such as `vfrc_pdps`, `vpcmov`, `vpcom`, `vphaddsub`, `vpma`, `vpperm`, `vprot`, `amd_vpshift`, `fma_128_256`, `fma_128_m32`, `fma_128_m64`, `xsaveopt64`, `movbe`, several BMI/ADX VEX GPR helper groups, `bextr`, `invpcid`, `intel_SHA*`, `xop_gpr_reg_rm_09`, `now3d`, `cmpxchg16b`, `invlpga`, `skinit`, `svm_rax`, `padlock`, `cyrixmmx`, `pmachriw`, `rdwrshr`, `rsdc`, `cyrixsmm`, `svdc`, `ibts`, `umov`, and `xbts`.
- `add_insn()` calls append `Insn` objects into global `insns`. Visible instruction families include AMD SSE4a non-temporal scalar stores, AMD XOP vector instructions, AMD FMA4, Intel XSAVE/XSAVEOPT, MOVBE, BMI1/BMI2, INVPCID, SHA, SMAP, ADX, AMD TBM, 3DNow!, AMD syscall/SVM/Zen-era additions, VIA PadLock, Cyrix MMX/SMM, and obsolete or undocumented opcodes.
- `Operand(...)` entries describe each group form's parser-visible operand contract and encoder placement, using types such as `SIMDReg`, `SIMDRM`, `Mem`, `RM`, `Reg`, `Imm`, `MemrAX`, `MemEAX`, `Creg`, and `SegReg`, with destinations like `Spare`, `EA`, `VEX`, `VEXImmSrc`, `Imm`, and `AdSizeEA`.
- Encoding metadata uses `cpu`, `suffix`, `opersize`, `def_opersize_64`, `prefix`, `opcode`, `spare`, `vex`, `vexw`, `xop`, `xopw`, `only64`, `not64`, `onlyavx`, and modifier names such as `Op1Add`, `Op2Add`, `SpAdd`, `PreAdd`, and `Imm8`.
- `finalize_insns()` is invoked at line 8470. It consumes all instruction/group registrations accumulated across the whole file, resolves GAS/NASM parser keyword entries, expands GAS suffix forms, detects duplicate parser keywords, computes automatic CPU and misc flags, and fills global `gas_insns` and `nasm_insns`.
- Prefix registration after finalization adds operand-size prefixes (`o16/o32/o64` for NASM, `data16/data32/data64`, `word/dword/qword` for GAS), address-size prefixes (`a16/a32/a64`, `addr16/addr32/addr64`, `aword/adword/aqword`), lock/rep variants, GAS branch-hint segment prefixes (`ht`, `hnt`), and explicit GAS REX/REX64 prefixes.
- Output generation writes generator products in the current working directory: `output_groups(open("x86insns.c", "wt"))`, `output_gas_insns(open("x86insn_gas.gperf", "wt"))`, and `output_nasm_insns(open("x86insn_nasm.gperf", "wt"))`.

## Control Flow

Control flow is mostly linear module import/execution: declarations are executed immediately and mutate global registries. Several loops compact large instruction matrices:

- The `vpcom` loop maps element suffixes (`b`, `d`, `w`, `q`, unsigned variants) to opcode modifiers, then creates immediate-condition forms plus named condition forms (`lt`, `le`, `gt`, `ge`, `eq`, `neq`, `false`, `true`) and `ne` aliases.
- The `vprot` and `amd_vpshift` loops enumerate byte/word/dword/qword suffixes and derive modifier opcodes arithmetically.
- The FMA4 scalar loop creates `fma_128_m32` and `fma_128_m64` group forms for register and memory variants, including an alternate operand ordering when `vexw=1`.
- The MOVBE loop creates `w/l/q` load and store forms with matching operand sizes and opcodes `0F 38 F0` and `0F 38 F1`.
- BMI/ADX/TBM helper loops create 32-bit `l` and 64-bit `q` suffixed group forms, generally excluding 16-bit forms.
- The `sysret` loop creates unsuffixed, `l`, and `q` spellings with the same opcode and privileged AMD CPU flags.
- The prefix loops generate paired NASM/GAS operand-size and address-size prefixes, and generate 16 GAS explicit REX names from REX bit suffix combinations.

After all instruction groups are registered, `finalize_insns()` is a major control-flow boundary: instruction registration is closed, parser maps are built, and prefix registration happens afterward by directly adding `Prefix` objects into `gas_insns` and/or `nasm_insns`. The final three output calls serialize the completed group table and parser keyword maps.

## State And Data Effects

- The chunk mutates `groups`, `groupnames_ordered`, and `insns` until line 8468, then mutates `gas_insns` and `nasm_insns` through `finalize_insns()` at line 8470.
- Prefix registration after finalization mutates `gas_insns` and `nasm_insns` again, this time inserting `Prefix` entries instead of `Insn` entries. Prefix names may share the same generated gperf namespace as instructions, so name collisions are a real global-state concern.
- `GroupForm` construction normalizes some metadata before output. For example, VEX forms add `ONLY_AVX` and convert `prefix` into VEX pp bits; XOP forms encode XOP W/L bits into `special_prefix`; 32-bit `Reg`/`RM`/`Imm` operands can add `CPU_386`; 64-bit operands or `opersize=64` add `ONLY_64`.
- Many instructions in this chunk rely on automatic CPU inference from their groups by leaving `cpu` unset on `add_insn()`. Others override CPU at the instruction level, such as `xgetbv`, `xsetbv`, `tzcnt`, BMI/ADX mnemonics, SHA mnemonics, and some 3DNow!/Athlon forms.
- Final output writes files as side effects in the process working directory, not relative to the script path. Running this script from a different directory changes where the generated files appear.

## Dependencies

- This chunk depends on earlier definitions of `Operand`, `GroupForm`, `Insn`, `Prefix`, `add_group`, `add_insn`, `add_prefix`, `finalize_insns`, `output_groups`, `output_gas_insns`, and `output_nasm_insns`.
- It depends on many reusable groups defined before this chunk, including `threebyte`, `twobyte`, `twobytemem`, `onebyte`, and `cnt`. For example `xgetbv`, `xsetbv`, `clac`, `stac`, `swapgs`, `rdtscp`, SVM single-opcode instructions, and `monitorx`/`mwaitx`/`clzero` reference `threebyte`; `xsave`, `xrstor`, `xsaveopt`, and `prefetch` use `twobytemem`; `tzcnt` and `lzcnt` use `cnt`.
- The beginning of this requested range is a continuation from the previous chunk: line 7536 is the tail of the `movntsd` group form that starts before line 7536. The `add_insn("movntsd", "movntsd")` call depends on that group being complete.
- Generated C output depends on downstream C enum and struct definitions for operand types, operand sizes, operand destinations, CPU flags, misc flags, GAS suffix flags, and modifier constants. This Python chunk emits symbolic names such as `OPT_SIMDReg`, `OPA_VEXImmSrc`, `MOD_Op1Add`, and `CPU_XOP`; those must exist in the Yasm x86 backend.
- The generated `.gperf` files depend on gperf-compatible formatting from `output_insns()` and on parser code expecting `insnprefix_gas_find` and `insnprefix_nasm_find` lookup functions.

## Risks And Invariants

- Instruction keyword uniqueness is global. `finalize_insns()` raises on duplicate GAS or NASM keywords; adding an instruction or prefix name in this chunk can collide with any earlier chunk.
- Group names are global and intentionally reused for multiple forms. A new `add_group()` with an existing name expands that group for every `add_insn()` referencing it, including references outside the local visual section.
- Modifier order is part of the encoding contract. For helper groups with `modifiers=["PreAdd", "Op1Add", "Op2Add"]` or similar, the numeric list passed to `add_insn()` must align exactly with those modifier slots.
- VEX/XOP operand destinations encode operand placement, not just documentation. Swapping `Spare`, `EA`, `VEX`, or `VEXImmSrc` changes ModRM/VEX/imm-source encoding.
- `GroupForm.__str__()` supports only up to four modifiers and three CPU entries. Several visible forms are near those limits, especially CPU lists with architectural generation plus feature/vendor/privilege flags.
- Suffix behavior is subtle. `suffix=sfx` on groups appends a `Z` suffix unless `req_suffix` is set, so GAS may accept both suffixed and unsuffixed forms for some groups. That behavior is inherited from `GroupForm`, not explicit in this chunk.
- The `bextr` group mixes BMI1 VEX and TBM XOP alternate forms under one mnemonic. CPU and misc flag inference therefore depends on the combined forms unless overridden, and a consumer must distinguish the register-third-operand form from the immediate-third-operand form.
- `finalize_insns()` occurs before prefix insertion. Prefix names are assigned straight into parser dictionaries by `add_prefix()` and do not go through the same duplicate checks as instruction keywords in `finalize_insns()`.
- The output calls open files without context managers. In normal script termination the files close, but exceptions during output could leave partially written generated artifacts.

## Unresolved Cross-Chunk References

- The full definition of the `movntsd` group starts before line 7536, so this chunk alone cannot verify its `cpu`, `prefix`, `opcode`, or first operand line.
- Earlier instruction groups referenced by this chunk (`threebyte`, `twobyte`, `twobytemem`, `onebyte`, `cnt`, and general infrastructure groups) are outside the requested range.
- The definitions of helper classes and finalization/output functions are outside the chunk; this report infers their effects from nearby inspected code rather than from definitions inside lines 7536-8516.
- CPU feature ordering and valid flag names are declared near the top of the file, outside this chunk. Correctness of flags such as `XOP`, `FMA4`, `XSAVEOPT`, `INVPCID`, `SHA`, `SMAP`, `ADX`, `TBM`, `SVM`, `PadLock`, `Cyrix`, `SMM`, `Obs`, and `Undoc` depends on those earlier tables and downstream C constants.
- The generated files are not shown here. Whether all emitted symbolic constants are accepted by the backend depends on C-side definitions and build integration outside this chunk.
