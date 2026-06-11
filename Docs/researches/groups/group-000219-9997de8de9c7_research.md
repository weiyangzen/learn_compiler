## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-reloc-8.s`
Purpose: large Alpha ELF relocation coverage sample built from kernel-like init/mount code. Important symbols/config: `.arch ev6`, GP setup via `!gpdisp`, data objects like `mount_initrd`, `root_mountflags`, `rd_doload`, strings/dispatch tables in `.init.setup`, and functions such as `load_ramdisk`, `try_name`, `name_to_dev_t`, `prepare_namespace`. Dependencies: Alpha GAS relocation syntaxes (`!literal`, `!gprel`, `!gprelhigh/low`, `!lituse_jsr`, `!samegp`) plus many external symbols (`sys_*`, `simple_strtoul`, `printk`, `panic`, etc.). Integration role: stress test for assembler/linker relocation emission across code, data, calls, same-GP branches, and init sections. Risks/study: semantically kernel-like but used here mainly as relocation stimulus; many externals are unresolved by design, so study reloc tags and section layout rather than program behavior.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-tls-1.s`
Purpose: positive Alpha TLS relocation syntax matrix. Important symbols/config: `!tlsgd`, `!tlsldm`, `!gotdtprel`, `!dtprelhi/lo`, `!dtprel`, `!gottprel`, `!tprelhi/lo`, `!tprel`, paired with `__tls_get_addr`. Dependencies: Alpha TLS relocation parser and literal/jsr use tracking. Integration role: verifies assembler accepts and encodes all main TLS access models. Risks/study: no expected diagnostics inline, so value is in emitted relocs, especially GD/LDM pairing discipline.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-tls-2.s`
Purpose: negative/edge TLS pairing test for Alpha lituse bookkeeping. Important symbols/config: mixed `!lituse_tlsgd`, `!lituse_tlsldm`, `!lituse_jsr`, repeated numeric tags, duplicate/nonmatching `!tlsgd` and `!tlsldm` loads. Dependencies: assembler consistency checks between tagged literal loads and subsequent `jsr` uses. Integration role: exercises error detection or corner-case acceptance around TLS relocation tag matching. Risks/study: repeated tag numbers intentionally create ambiguity; compare with `elf-tls-1.s` to see valid sequencing.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-tls-3.s`
Purpose: another Alpha TLS misuse/ordering test. Important symbols/config: bare `__tls_get_addr` literal loads, missing operand loads before lituse, duplicated literal tags, and mismatched GD/LDM call annotations. Dependencies: TLS relocation/lituse validator. Integration role: checks that assembler tracks tag identity and required instruction ordering, not just presence of syntax. Risks/study: file is minimal but intentionally malformed in sequencing.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-usepv-1.s`
Purpose: positive `.usepv` directive coverage. Important symbols/config: `.usepv foo, no` and `.usepv bar, std` attached to local labels. Dependencies: Alpha ELF procedure value metadata handling. Integration role: validates accepted `.usepv` policy keywords on symbol definitions. Risks/study: behavior is metadata-only; no relocation or codegen diversity beyond `nop`.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-usepv-2.s`
Purpose: `.usepv` error-path coverage. Important symbols/config: `.usepv foo, bar` uses a nonstandard policy token. Dependencies: directive parser/diagnostics. Integration role: ensures invalid second operand is rejected. Risks/study: minimal by design; only useful with testsuite expected stderr.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/fp.s`
Purpose: Alpha floating-constant directive encoding test. Important symbols/config: `.t_floating`, `.d_floating`, `.g_floating`, `.s_floating`, `.f_floating` with commented expected byte patterns. Dependencies: target-specific floating literal encoders and endian layout. Integration role: regression test for non-IEEE/VAX-style Alpha data pseudo-ops. Risks/study: comments are the only expected encoding oracle; last `.long` padding helps objdump alignment.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/unop.s`
Purpose: Alpha no-op/unop instruction acceptance test. Important symbols/config: standalone `unop` plus `ldq_u` forms using `$0/$30/$31`. Dependencies: opcode table and register parser. Integration role: confirms encoding/printing of `unop` and unaligned load variant. Risks/study: tiny smoke test only; no error cases.

## `sources/binutils-gdb/gas/testsuite/gas/arc/adc.s`
Purpose: ARC operand/suffix coverage for `adc`. Important symbols/config: register aliases, small/large immediates, symbol operand `foo`, condition-code suffixes, and flag-setting `.f`. Dependencies: ARC encoder for 3-operand arithmetic, immediate range selection, and conditional/flag suffix parsing. Integration role: broad positive matrix for one opcode family. Risks/study: includes out-of-range literals too, likely to force limm encodings rather than errors; compare with explicit `*-err.s` files for true negatives.

## `sources/binutils-gdb/gas/testsuite/gas/arc/add.s`
Purpose: same matrix as `adc.s` but for core `add`. Important symbols/config: register/immediate/symbol forms, condition suffixes, `.f`. Dependencies: ARC ALU encoder and limm handling. Integration role: baseline positive add test used to catch parser or encoding regressions. Risks/study: useful sibling for relaxation tests later in manifest.

## `sources/binutils-gdb/gas/testsuite/gas/arc/add_s-err.s`
Purpose: negative test for ARC EM code-density `add_s` restrictions. Important symbols/config: `dg-options "--mcpu=arc700"` and inline `dg-error` expectations for register class and immediate bounds. Dependencies: testsuite harness plus architecture gating in ARC backend. Integration role: verifies `add_s` is rejected on non-ARCv2/invalid operand combinations. Risks/study: best read with `dg-error` strings as expected behavior contract.

## `sources/binutils-gdb/gas/testsuite/gas/arc/add_s.s`
Purpose: positive smoke test for compact `add_s`. Important symbols/config: register form and `pcl` form. Dependencies: ARC short-instruction encoder. Integration role: validates accepted code-density encodings. Risks/study: coverage is intentionally tiny; architecture assumptions come from surrounding harness.

## `sources/binutils-gdb/gas/testsuite/gas/arc/and.s`
Purpose: positive matrix for ARC `and`. Important symbols/config: same coverage pattern as `add.s`, including `.f` and condition suffixes. Dependencies: logic-op encoder and immediate parsing. Integration role: checks reusable operand machinery on a non-arithmetic ALU op. Risks/study: mostly parser/encoder breadth, not semantics.

## `sources/binutils-gdb/gas/testsuite/gas/arc/asl.s`
Purpose: positive matrix for ARC `asl`. Important symbols/config: register/immediate/symbol forms, condition suffixes, `.f`. Dependencies: shift-op encoding and immediate handling. Integration role: ensures shift opcode shares operand rules with generic ALU forms where allowed. Risks/study: compare with `asr.s`/`lsr.s`/`ror.s` for symmetry.

## `sources/binutils-gdb/gas/testsuite/gas/arc/asm-errors-2.s`
Purpose: minimal negative parser test. Important symbols/config: `dsp_fp_cmp r0` with missing operands. Dependencies: ARC mnemonic arity validation. Integration role: ensures assembler emits an argument-count diagnostic for extension opcode syntax. Risks/study: no inline `dg-error`, so expectation lives in companion `.l`/stderr baseline outside prompt.

## `sources/binutils-gdb/gas/testsuite/gas/arc/asm-errors-3.s`
Purpose: negative syntax/slotting test under `.cpu ARCHS`. Important symbols/config: delayed branches `bl.d`, memory ops after delay slots, branch forms using `@foo` and local labels, `ei_s 1`. Dependencies: ARC delay-slot rules, operand parsing, and architecture legality checks. Integration role: exercises multi-instruction diagnostic paths, not just one-line syntax errors. Risks/study: sequence matters; several lines likely test forbidden delay-slot occupants.

## `sources/binutils-gdb/gas/testsuite/gas/arc/asm-errors.s`
Purpose: negative general assembler diagnostics. Important symbols/config: illegal doubled suffix combinations like `adc.al.ra`, `adc.eq.eq`, and an absurdly overlong `add` operand list. Dependencies: suffix conflict detection and max-operand parsing. Integration role: catches parser robustness issues. Risks/study: small but high-signal for syntax-layer regressions.

## `sources/binutils-gdb/gas/testsuite/gas/arc/asr.s`
Purpose: positive matrix for ARC `asr`. Important symbols/config: same ALU/shift coverage template. Dependencies: arithmetic right shift encoding. Integration role: validates signed-shift operand acceptance. Risks/study: mostly parity coverage with `asl`/`lsr`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-autodetect-1.s`
Purpose: ARC attribute auto-detection stimulus. Important symbols/config: `.cpu archs`, SDA relocation `@a@sda`, TLS GD relocation `@var@tlsgd`, and PLT branch `@a@plt`. Dependencies: backend attribute inference from used ISA/ABI features. Integration role: checks that emitted ARC attributes reflect observed relocations/features, not just `.cpu`. Risks/study: no explicit `.arc_attribute`; inference is the point.

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-cpu-a601.s`
Purpose: CPU attribute selection smoke test. Important symbols/config: `.cpu arc601`. Dependencies: CPU-name normalization and ELF attribute emission. Integration role: verifies one specific CPU maps to expected metadata. Risks/study: content-free aside from directive.

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-cpu-a700.s`
Purpose: same as above for `ARC700`. Important symbols/config: `.cpu ARC700`. Dependencies: case-insensitive CPU parsing. Integration role: attribute emission regression test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-cpu-em.s`
Purpose: CPU attribute smoke test for `em`. Important symbols/config: `.cpu em`. Dependencies: EM core selection. Integration role: verifies emitted attributes/ISA set. Risks/study: pairs with many EM-specific opcode tests later.

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-cpu-hs.s`
Purpose: CPU attribute smoke test for `hs`. Important symbols/config: `.cpu hs`. Dependencies: HS core selection and attribute emission. Integration role: baseline metadata test for HS. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-name.s`
Purpose: explicit ARC attribute directive coverage. Important symbols/config: many `.arc_attribute` tags for PCS, CPU base/name/variation, ABI knobs, ISA strings/options. Dependencies: ARC ELF attribute encoder for integer and string payloads. Integration role: checks symbolic tag names and emission order/format. Risks/study: good reference for ARC attribute vocabulary visible to GAS.

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-override-mcpu.s`
Purpose: conflict-resolution test between source `.cpu` and external `--mcpu` harness option. Important symbols/config: `.cpu EM`. Dependencies: command-line override logic. Integration role: verifies final attribute/ISA choice is not solely source-driven. Risks/study: meaning depends on testsuite driver.

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-rf16.s`
Purpose: attribute affects register-set legality. Important symbols/config: `.arc_attribute Tag_ARC_ABI_rf16,1` with `mov r8,0` and `mov r16,0`. Dependencies: ABI RF16 handling and register-range validation. Integration role: checks emitted ABI attribute and instruction acceptance/rejection interplay. Risks/study: whether `r16` is allowed is the key edge.

## `sources/binutils-gdb/gas/testsuite/gas/arc/b.s`
Purpose: positive branch mnemonic family coverage. Important symbols/config: unconditional/conditional aliases (`b`, `bal`, `bz`, etc.), delayed `.d` and non-delayed `.nd` forms with explicit `nop`. Dependencies: branch alias mapping, condition parser, delay-slot encoding. Integration role: ensures the branch namespace and slot suffixes assemble correctly. Risks/study: alias richness is the main study point.

## `sources/binutils-gdb/gas/testsuite/gas/arc/bic.s`
Purpose: positive matrix for ARC `bic`. Important symbols/config: same ALU coverage pattern as `add.s`. Dependencies: bit-clear encoder and conditional suffix support. Integration role: logic-op regression coverage. Risks/study: none beyond generic parser breadth.

## `sources/binutils-gdb/gas/testsuite/gas/arc/bl.s`
Purpose: positive call/branch-link mnemonic family coverage. Important symbols/config: `bl*` condition aliases, delayed/non-delayed forms, `nop_s` in delay slots. Dependencies: link-branch encoding and alias resolution. Integration role: tests call-like branch namespace separately from plain `b`. Risks/study: compare with `b.s` and `jl.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/blank.s`
Purpose: empty-file baseline. Important symbols/config: comment only. Dependencies: assembler must handle no-op input cleanly. Integration role: sanity case for testsuite harness. Risks/study: none.

## `sources/binutils-gdb/gas/testsuite/gas/arc/brk.s`
Purpose: smoke test for `brk` in instruction stream. Important symbols/config: normal ALU ops around `brk`. Dependencies: opcode recognition and instruction sequencing. Integration role: confirms `brk` neither swallows following code nor requires special section context. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cl-warn.s`
Purpose: command-line compatibility warning test. Important symbols/config: `dg-options "--mcpu=archs -mdpfp"` and expected invalid FPX option error. Dependencies: option parser and CPU/feature compatibility checks. Integration role: validates front-end diagnostics before assembly proper. Risks/study: source body is irrelevant; harness directives carry meaning.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-em-err.s`
Purpose: architecture gating negative test for `.cpu em`. Important symbols/config: `sub_s r15,r2,r15` with expected error. Dependencies: EM core feature table and register constraints. Integration role: ensures `.cpu em` alone does not imply code-density support. Risks/study: pairs with `cpu-em4-err.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-em4-err.s`
Purpose: positive counterpart showing `.cpu em4` has code-density support. Important symbols/config: same `sub_s` form without expected error. Dependencies: EM4 feature enablement. Integration role: distinguishes EM vs EM4 capability mapping. Risks/study: filename says `-err` but source is effectively acceptance-oriented.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-fpuda-err.s`
Purpose: mixed positive/negative feature gating for `em4_fpuda`. Important symbols/config: accepted `sub_s` and `dmulh11`, rejected `fadd`. Dependencies: code-density and FPUDA feature tables. Integration role: verifies precise instruction subset exposure, not broad FPU enablement. Risks/study: good compact feature-profile specimen.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-hs-err.s`
Purpose: HS feature gating test. Important symbols/config: accepted `sub_s`, rejected `dmulh11`. Dependencies: HS opcode availability tables. Integration role: confirms code-density present but FPUDA absent on HS. Risks/study: mirrors previous file for different CPU.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-pseudop-1.s`
Purpose: source `.cpu` plus extra command-line feature options test. Important symbols/config: `.cpu EM`, `sub_s`, `dsubh12`. Dependencies: pseudo-op CPU selection plus external feature-extension options. Integration role: verifies optional command-line capabilities can augment `.cpu`. Risks/study: exact expectation depends on harness flags not shown here.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-pseudop-2.s`
Purpose: smaller variant of previous CPU pseudo-op test. Important symbols/config: `.cpu EM` and `sub_s`. Dependencies: source CPU plus harness options. Integration role: likely isolates code-density augmentation without FP extensions. Risks/study: again depends on unseen runner options.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-quarkse-err.s`
Purpose: QuarkSE-EM capability coverage. Important symbols/config: `.cpu quarkse_em`, code-density op, DPFP/SPFP ops, and `dsp_fp_div`. Dependencies: composite CPU profile enabling multiple extension families. Integration role: regression test for large feature bundle mapping. Risks/study: despite filename, source has no inline expected errors; likely acceptance baseline.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-warn1.s`
Purpose: warning test for `.cpu` conflicting with `--mcpu`. Important symbols/config: source `.cpu EM` plus harness `--mcpu=arc700`, expected warning. Dependencies: override warning logic. Integration role: ensures conflict is surfaced, not silent. Risks/study: directive line itself carries expected message annotation.

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-warn2.s`
Purpose: multiple `.cpu` directive rejection. Important symbols/config: `.cpu EM` then `.cpu HS` with expected error. Dependencies: single-CPU-directive state tracking. Integration role: catches accidental target redefinition in one file. Risks/study: clean syntax-level policy test.

## `sources/binutils-gdb/gas/testsuite/gas/arc/dis-inv.s`
Purpose: disassembler/assembler support test for HS invalidation/locking ops. Important symbols/config: `.cpu HS`, `llockd`, `scondd`. Dependencies: HS opcode table and objdump round-trip. Integration role: verifies newer synchronization mnemonics print/assemble correctly. Risks/study: no control-flow context; purely mnemonic coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arc/dsp.s`
Purpose: large ARC DSP opcode disassembly coverage set. Important symbols/config: many DSP/vector/media mnemonics spanning accumulators, MAC, multiply, saturation, vector ops. Dependencies: DSP extension opcode tables and disassembler pretty-printing. Integration role: broad regression corpus for rare opcodes sharing encoding space. Risks/study: mostly mnemonic inventory; no explicit architecture directives, so harness likely enables needed extension.

## `sources/binutils-gdb/gas/testsuite/gas/arc/ext2op.s`
Purpose: custom extension-style 2-operand instruction syntax coverage using `dsp_fp_sqrt`. Important symbols/config: registers, shimm/limm immediates, symbol operand, `.f` forms. Dependencies: extension opcode operand parser. Integration role: checks generic 2-op operand machinery used by ARC extension mnemonics. Risks/study: compare with `ext3op.s`, `extb.s`, `extw.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/ext3op.s`
Purpose: generic 3-operand extension instruction coverage with `dsp_fp_div`. Important symbols/config: full matrix of register/immediate/condition/`.f` combinations. Dependencies: 3-op extension encoder and suffix parsing. Integration role: heavy positive coverage for extension op template. Risks/study: broad parser exercise; semantics unimportant.

## `sources/binutils-gdb/gas/testsuite/gas/arc/extb.s`
Purpose: 2-operand sign/zero-extension-like opcode coverage using `extb`. Important symbols/config: reg/immediate/symbol inputs and `.f` variants. Dependencies: 2-op encoding and immediate classes. Integration role: tests core opcode family using same operand rules as many others. Risks/study: minimal beyond parser breadth.

## `sources/binutils-gdb/gas/testsuite/gas/arc/extensions.s`
Purpose: user-defined extension namespace test. Important symbols/config: `.extCondCode`, `.extCoreRegister`, then use in `add.isbusy`, `add rwscreg,...`, etc. Dependencies: ARC extensibility pseudo-ops and integration into parser/register tables. Integration role: confirms custom condition codes and core registers become immediately usable in instructions. Risks/study: good compact example of extension metaprogramming in GAS.

## `sources/binutils-gdb/gas/testsuite/gas/arc/extw.s`
Purpose: same as `extb.s` but for `extw`. Important symbols/config: reg/immediate/symbol plus `.f` coverage. Dependencies: 2-op parser. Integration role: another opcode-family regression point. Risks/study: mostly redundant by design.

## `sources/binutils-gdb/gas/testsuite/gas/arc/flag.s`
Purpose: coverage for ARC `flag` instruction and conditional forms. Important symbols/config: register operand, many immediate bitmasks, `flag.lt`, `flag.gt`, `flag.ge`. Dependencies: special-instruction operand restrictions and condition suffix handling. Integration role: checks unusual opcode taking either register or literal control values. Risks/study: immediate values likely probe bitfield encoding boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/arc/fpu.s`
Purpose: ARC FPU disassembly coverage where encodings overlap FPX. Important symbols/config: scalar conversion, compare, arithmetic, sqrt mnemonics. Dependencies: FPU extension opcode decode/printer selection. Integration role: prevents ambiguity regressions in disassembler naming. Risks/study: comment explains overlap rationale; source is primarily for objdump expectations.

## `sources/binutils-gdb/gas/testsuite/gas/arc/hregs-err.s`
Purpose: negative test for high-register restrictions in short forms. Important symbols/config: `.cpu HS`, `ld_s`, `add_s`, `mov_s.ne` with expected errors around `r32`, `pcl`, and range checks. Dependencies: HS register aliases and compact-encoding operand validator. Integration role: ensures assembler enforces special short-form register subsets. Risks/study: precise diagnostics matter; inline `dg-error` strings are part of contract.

## `sources/binutils-gdb/gas/testsuite/gas/arc/inline-data-1.s`
Purpose: inline data encoding sanity in `.text`. Important symbols/config: `.word 0xaabbccdd`, `.short 0xeeff`. Dependencies: endianness-sensitive data emitters and disassembly/data mapping. Integration role: confirms raw data survives in code sections. Risks/study: often paired with objdump output checks.

## `sources/binutils-gdb/gas/testsuite/gas/arc/j.s`
Purpose: positive jump mnemonic family coverage. Important symbols/config: `j*` condition aliases, local/external labels, and immediate `0`. Dependencies: jump alias resolution and relocation generation for external labels. Integration role: complements `b.s`/`bl.s` for jump-format instructions. Risks/study: `external_text_label` ensures nonlocal relocation path is exercised.

## `sources/binutils-gdb/gas/testsuite/gas/arc/jl.s`
Purpose: limited coverage for `jl` and `jlnz.d`. Important symbols/config: label target, register-indirect delayed form, `jlal`. Dependencies: jump-and-link syntax variants and delay-slot handling. Integration role: catches parsing differences from `j`/`bl`. Risks/study: compact but targeted at special `jl` forms.

## `sources/binutils-gdb/gas/testsuite/gas/arc/jli-1.s`
Purpose: JLI relocation and special section layout test. Important symbols/config: `.cpu em4`, `jli_s __jli.foo`, `.jlitab,"axG",...,comdat`, weak symbol `__jli.foo`, branch to `@foo`. Dependencies: ARC JLI relocations (`R_ARC_JLI_SECTOFF`), comdat/group section support. Integration role: verifies assembler emits JLI table references and section flags correctly. Risks/study: ABI/tooling-relevant because section naming/COMDAT semantics matter to linker.

## `sources/binutils-gdb/gas/testsuite/gas/arc/ld.s`
Purpose: basic load syntax coverage. Important symbols/config: `ld/ldb/ld.a/ldw.x/ldw.x.a`, absolute `[0]`, signed offsets. Dependencies: load-addressing-mode parser. Integration role: smoke test for multiple width/index/autoincrement variants. Risks/study: lighter than `ld2.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/ld2.s`
Purpose: broader `ld`/`lr` addressing coverage. Important symbols/config: plain loads, symbol memory operand `[foo]`, absolute `[900]`, negative offsets, and auxiliary register load `lr r0,[status]`. Dependencies: normal memory and AUX-register addressing parsers. Integration role: validates both memory and `lr` instruction syntaxes in one file. Risks/study: `status` names the AUX-register alias path.

## `sources/binutils-gdb/gas/testsuite/gas/arc/leave_enter.s`
Purpose: compact prologue/epilogue register-list syntax coverage. Important symbols/config: `.cpu HS`, many `leave_s`/`enter_s` register sets including ranges and special regs `fp/blink/pcl`. Dependencies: register-list parser and HS code-density encoding. Integration role: important ABI-ish syntax test for compact frame management. Risks/study: set-combination legality is the main edge surface.

## `sources/binutils-gdb/gas/testsuite/gas/arc/lp.s`
Purpose: loop/branch `lp*` mnemonic family coverage. Important symbols/config: many condition aliases ending at `text_label`, with leading `nop_s`. Dependencies: loop instruction alias mapping and branch-target encoding. Integration role: validates a separate branch-like namespace specific to ARC loop setup. Risks/study: compact file but wide alias coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arc/lpcount-err.s`
Purpose: negative test for `LP_COUNT` restrictions. Important symbols/config: `.cpu HS`, `mpy/ld/div` using `lp_count` as destination with expected errors. Dependencies: special-register hazard rules for multi-cycle ops. Integration role: ensures assembler rejects architecturally forbidden destinations. Risks/study: diagnostics are semantic, not syntax-only.

## `sources/binutils-gdb/gas/testsuite/gas/arc/lsr.s`
Purpose: positive matrix for ARC `lsr`. Important symbols/config: same ALU/shift template. Dependencies: logical right shift encoding. Integration role: parser/encoder coverage symmetry. Risks/study: compare with `asr`/`ror`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/mov.s`
Purpose: comprehensive ARC `mov` coverage. Important symbols/config: reg-reg, shimm/limm, symbol `@foo`, condition suffixes, `.f`, and combined condition+flag forms. Dependencies: move pseudo/real encoding selection and condition handling. Integration role: high-value baseline because `mov` has many encodings and corner cases. Risks/study: includes unusual destination immediate forms like `mov 0,r2`, reflecting ARC operand flexibility.

## `sources/binutils-gdb/gas/testsuite/gas/arc/noargs_a7.s`
Purpose: no-operand mnemonic recognition for ARC700. Important symbols/config: `.cpu ARC700`, instructions like `rtie`, `sleep`, `nop_s`, `trap0`, `rtsc`. Dependencies: opcode table keyed by architecture. Integration role: quick sweep ensuring mnemonic availability on ARC700. Risks/study: absence of operands makes this mostly name/arch gating coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arc/noargs_hs.s`
Purpose: no-operand mnemonic recognition for ARC HS. Important symbols/config: `swi`, `clri`, `seti`, `dsync`, etc. Dependencies: HS opcode table. Integration role: complements ARC700 coverage for a different ISA subset. Risks/study: useful for feature-delta spotting.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nop.s`
Purpose: minimal `nop_s` smoke test. Important symbols/config: single short NOP. Dependencies: code-density opcode recognition. Integration role: simplest positive assembly case. Risks/study: none.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-0.s`
Purpose: CPU selection baseline for NPS400. Important symbols/config: `.cpu NPS400`, `nop`. Dependencies: CPU parser and arch enablement. Integration role: establishes NPS400 target acceptance before larger opcode files. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-1.s`
Purpose: broad NPS400 instruction family coverage. Important symbols/config: `movb/movh/movbi`, `decode/encode`, `fbset/fbclr`, `rflt`, CRC macro-generated variants. Dependencies: NPS400 backend, macro expansion, unusual immediate field encodings. Integration role: high-density positive corpus for specialized media/checksum ops. Risks/study: macros are the key structure; they generate many operand-class permutations efficiently.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-10.s`
Purpose: NPS400 atomic exchange opcode coverage. Important symbols/config: `exc` with address-space tags `[xa:]`, `[sd:]`, `[xd:]`, plus `.di` and `.f` suffix combos. Dependencies: extended memory-space parser and suffix composition rules. Integration role: validates atomic op syntax across address spaces and modifiers. Risks/study: address qualifier parsing is the core edge.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-11.s`
Purpose: exhaustive NPS400 copy/memory-transfer syntax coverage. Important symbols/config: `cp16/cp32` between `cm`, `xa`, `jid`, `sd`, `xd` spaces; optional `.na`; optional destination register; many offset/index forms. Dependencies: very rich address-space grammar and operand form selection. Integration role: stress test for one of the most complex ARC parsers. Risks/study: huge combinatorial file; focus on address-space qualifiers and optional trailing index operands.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-12.s`
Purpose: miscellaneous NPS400 opcode coverage. Important symbols/config: `whash`, `mcmp` with `.s/.m`, `asri`/`rspi`, `wkup`, `getsti/getrtc`, and special branches `bnj/bnm/bnt`. Dependencies: mixed specialized parsers, core-register/address-space syntax, and suffix composition. Integration role: fills opcode gaps not covered by grouped files. Risks/study: heterogeneous file; treat each mnemonic family independently.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-2.s`
Purpose: NPS400 scheduler/control instruction coverage. Important symbols/config: `schd.*`, `sync.*`, `hwschd.off/restore`. Dependencies: zero/one/two-operand control-op parsers with dot-suffix namespaces. Integration role: ensures control op mnemonic tables accept all documented variants. Risks/study: compact but exposes dot-suffix disambiguation.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-3.s`
Purpose: NPS400 extended load/store macro coverage. Important symbols/config: `xldst_test` macro emits `xldb/xldw/xld/xstb/xstw/xst` against absolute and symbolic addresses. Dependencies: macro expansion and extended addressing encodings. Integration role: checks address literal ranges and symbolic relocation acceptance for xld/xst family. Risks/study: the macro keeps focus on address operand encoding rather than mnemonic differences.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-4.s`
Purpose: small NPS400 cache/control opcode test. Important symbols/config: `dctcp`, `dcip`, `dcet` in 2-op and 3-op forms. Dependencies: specialized opcode parser. Integration role: positive smoke coverage for uncommon instructions. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-5.s`
Purpose: tiny NPS400 `dcacl` coverage. Important symbols/config: base and `.f` forms. Dependencies: opcode table and flag suffix support. Integration role: fills a specific mnemonic gap. Risks/study: trivial.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-6.s`
Purpose: macro-heavy NPS400 arithmetic/bitfield/hash/etc. coverage. Important symbols/config: reusable macros generate `addb/subb/adcb/sbcb`, bytewise logic ops, `div/mod/divm`, `qcmp`, `calcsd/calcxd`, `mxb`, wide add/sub/logic, `lbdsize`, `bdlen`, `csma/csms/...`, `zncv.*`, `hofs`, `hash`, `ldbit.*`. Dependencies: macro expansion, many immediate field encoders, suffix stacks. Integration role: large parser/encoder stress test for NPS400 ALU/media namespace. Risks/study: macros encode the operand taxonomy; reading macro shapes is more valuable than each generated line.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-7.s`
Purpose: NPS400 byte-lane rearrangement opcode coverage. Important symbols/config: `mrgb`, `mov2b`, `ext4b`, `ins4b`, `mov3b`, `mov4b`, `.cl` variants with many selector immediates. Dependencies: bitfield-immediate parser and special compact forms. Integration role: ensures assembler accepts dense selector syntax for byte-shuffle instructions. Risks/study: immediates likely map directly to encoded lane selectors.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-8.s`
Purpose: NPS400 allocator/free/job-control opcode coverage. Important symbols/config: `bdalc/bdfre`, `idxalc/idxfre`, `efabgt`, `jobget/jobdn/jobalc/jobbgt`, `cnljob`, `qseq`, with `cm`/`cjid` spaces and short forms. Dependencies: specialized address spaces and mixed register/immediate operand parsing. Integration role: broad positive coverage for queue/job-management instructions. Risks/study: semantics are opaque; syntax variety is the real target.

## `sources/binutils-gdb/gas/testsuite/gas/arc/nps400-9.s`
Purpose: NPS400 `dcmac` operand matrix. Important symbols/config: register vs immediate destination/source memory references `[cm:rX]` and `[cm:imm]`, plus small immediate multiplier operand. Dependencies: complex operand overloading and bounds checking. Integration role: stress test for one instruction family with many admissible forms. Risks/study: good file for understanding how the parser distinguishes `cm` memory and scalar immediates.

## `sources/binutils-gdb/gas/testsuite/gas/arc/or.s`
Purpose: positive matrix for ARC `or`. Important symbols/config: standard ALU coverage template. Dependencies: logic-op encoder and suffix parser. Integration role: generic regression coverage. Risks/study: redundant by design.

## `sources/binutils-gdb/gas/testsuite/gas/arc/pcl-print.s`
Purpose: pretty-print and parser coverage for `pcl` as base register. Important symbols/config: `.cpu HS`, `ld`, `ld_s`, alternate operand ordering `[0x10,pcl]`. Dependencies: `pcl` register alias and canonical printer. Integration role: ensures assembler/disassembler preserve preferred `pcl` syntax. Risks/study: formatting, not semantics, is the focus.

## `sources/binutils-gdb/gas/testsuite/gas/arc/pcl-relocs.s`
Purpose: ARC `@pcl` relocation generation test. Important symbols/config: `.cpu HS`, `add`, `ldd`, `ld` using `@var@pcl`. Dependencies: PCL-relative relocation emission for ALU and load ops. Integration role: ABI/tooling-relevant check for PC-relative data references. Risks/study: only reloc syntax matters; `@var` is intentionally undefined.

## `sources/binutils-gdb/gas/testsuite/gas/arc/pcrel-relocs.s`
Purpose: branch PC-relative relocation test. Important symbols/config: `.cpu HS`, `bne/blne/b/bl/bl_s @printf`. Dependencies: branch relocation selection for conditional/unconditional short/long forms. Integration role: validates non-PLT external branch relocation kinds. Risks/study: pairs naturally with `plt-relocs.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/pic-relocs.s`
Purpose: PIC/GOT relocation coverage. Important symbols/config: `.cpu HS`, `@var@gotpc`, `@var@gotoff`, `gp` and `pcl` usage. Dependencies: GOTPC and GOTOFF relocation emitters. Integration role: verifies assembler-side syntax for position-independent ARC sequences. Risks/study: central for linker/ABI interaction.

## `sources/binutils-gdb/gas/testsuite/gas/arc/plt-relocs.s`
Purpose: PLT relocation coverage for branches and ALU references. Important symbols/config: `.cpu HS`, `@printf@plt` in branches and `add r0,pcl,@printf@plt`. Dependencies: PLT relocation parsing and branch-vs-ALU encoding differences. Integration role: linker-facing relocation regression. Risks/study: contrasts with plain `pcrel-relocs.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/pseudos.s`
Purpose: pseudo-instruction lowering test, especially branch predicate aliases. Important symbols/config: `push/pop` and many `brgt/brhi/brle` forms annotated with intended canonical encodings. Dependencies: pseudo-op expander and comparison-immediate normalization. Integration role: checks semantic rewriting into real branch opcodes. Risks/study: comments are the study guide; they describe exact lowering targets.

## `sources/binutils-gdb/gas/testsuite/gas/arc/regnames.s`
Purpose: ambiguity test between labels and register names. Important symbols/config: labels `r0:`/`r1:`, expressions `@r1-@r0`, `@gp`, and SDA relocation. Dependencies: lexer/parser symbol-vs-register disambiguation. Integration role: prevents reserved-name collisions from breaking label handling. Risks/study: high-value parser edge case.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-add01.s`
Purpose: relaxation test from long `add ... @pcl` to shorter encoding. Important symbols/config: `.cpu EM`, label distance engineered with `nop` and `.align`. Dependencies: ARC instruction relaxation and PCL relocation range analysis. Integration role: ensures optimizer shrinks eligible add-immediate forms. Risks/study: file structure, not instruction semantics, is what matters.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-add02.s`
Purpose: relaxation test using expression `@.L1 - .` instead of explicit `@pcl`. Important symbols/config: same target CPU and layout. Dependencies: relaxation on arithmetic expressions equivalent to PCL-relative relocations. Integration role: ensures assembler recognizes alternative syntax. Risks/study: compare with `relax-add01.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-add03.s`
Purpose: relaxation path toward compact `add_s`. Important symbols/config: `.cpu EM`, register choices and label placement suited to `uimm3@pcl`. Dependencies: multi-step relaxer choosing short instruction form, not just shorter immediate encoding. Integration role: validates code-density-aware relaxation. Risks/study: register selection is intentional because `add_s` has tighter constraints.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-add04.s`
Purpose: another add relaxation case with `nop_s` alignment context. Important symbols/config: uses `pcl` base and different spacing. Dependencies: relaxer sensitivity to instruction sizes and alignment. Integration role: catches off-by-one/offset accounting bugs. Risks/study: subtle layout differences are the test payload.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-avoid1.s`
Purpose: anti-relaxation test. Important symbols/config: data in `.rodata`, code does `mov r4,@.LC2`. Dependencies: relaxer must avoid transforming symbol loads when semantics/section locality disallow it. Integration role: guards against overaggressive optimization. Risks/study: placement across sections is deliberate.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-avoid2.s`
Purpose: anti-relaxation for PLT call. Important symbols/config: `bl @test@plt`. Dependencies: relaxer must preserve PLT relocation semantics. Integration role: ensures linker-call indirection is not optimized away. Risks/study: tiny but ABI-critical.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-avoid3.s`
Purpose: anti-relaxation for weak-symbol branch. Important symbols/config: local `test` later marked `.weak`, branch `b test`. Dependencies: relaxer/linker interaction with weak binding. Integration role: prevents local-branch shrinking that would break symbol interposition semantics. Risks/study: weak binding is the key condition.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-b.s`
Purpose: branch relaxation coverage. Important symbols/config: spaced labels `foo`/`bar`, `bl @foo`, `b @foo`, plus filler instruction. Dependencies: branch relaxer choosing short/long forms. Integration role: validates branch-size optimization and address recalculation. Risks/study: alignment pads make distance deterministic.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-ld01.s`
Purpose: load relaxation from long `ld [pcl,limm]` to shorter form. Important symbols/config: `.cpu EM`, layout around `.L1`. Dependencies: load instruction relaxer and PC-relative offset range check. Integration role: complements `add`/`sub` relax tests for memory ops. Risks/study: alignment affects whether relaxation triggers.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-ld02.s`
Purpose: load relaxation all the way to `ld_s`. Important symbols/config: `ld r1,[r2,@.L1@pcl]`. Dependencies: short-form load relaxer plus register constraint awareness. Integration role: checks code-density relaxation path. Risks/study: chosen registers make short form legal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-mov01.s`
Purpose: `mov` immediate relaxation to `s12`. Important symbols/config: `.cpu EM`, expression `@.L1 - .`. Dependencies: immediate-range relaxer for move. Integration role: validates shrink from limm to shorter signed-immediate encoding. Risks/study: simple but common optimization path.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-mov02.s`
Purpose: `mov` relaxation to compact `mov_s`. Important symbols/config: destination `r1` and near label. Dependencies: code-density-aware immediate relaxer. Integration role: tests shortest available form selection. Risks/study: register choice matters.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-mpy01.s`
Purpose: multiplication relaxation to PCL-relative immediate form. Important symbols/config: `.cpu EM`, `mpy r1,r5,@.L1 - .`. Dependencies: relaxer support beyond add/sub/mov. Integration role: ensures less common ALU ops participate in relaxation. Risks/study: good sign of generic relax framework coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-sub01.s`
Purpose: sub relaxation with explicit `@pcl`. Important symbols/config: same structure as add tests. Dependencies: subtract-specific relaxation and sign handling. Integration role: catches regressions in transformed SUB encodings. Risks/study: compare with add family.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-sub02.s`
Purpose: sub relaxation using `@.L1 - .`. Important symbols/config: expression-based variant. Dependencies: same as above plus expression normalization. Integration role: syntax-path parity check. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-sub03.s`
Purpose: sub relaxation to `sub_s`. Important symbols/config: chosen registers and near target. Dependencies: code-density relaxation. Integration role: mirrors `relax-add03.s`. Risks/study: register constraints are implicit test data.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-sub04.s`
Purpose: final sub relaxation spacing/alignment variant. Important symbols/config: `nop_s` and explicit `pcl`. Dependencies: offset accounting in relaxer. Integration role: catches layout-sensitive bugs. Risks/study: structurally similar to add04.

## `sources/binutils-gdb/gas/testsuite/gas/arc/relocs-errors.s`
Purpose: negative relocation-suffix compatibility test. Important symbols/config: jump/jl/jeq with `@plt` and `@pcl`. Dependencies: relocation-type restrictions per instruction class. Integration role: ensures assembler rejects nonsensical reloc use on certain control-flow mnemonics. Risks/study: small but ABI-important.

## `sources/binutils-gdb/gas/testsuite/gas/arc/rlc.s`
Purpose: positive 2-op matrix for `rlc`. Important symbols/config: reg/immediate/symbol and `.f` forms. Dependencies: rotate-through-carry encoding. Integration role: parser coverage for another 2-op core instruction. Risks/study: same template as `rrc.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/ror.s`
Purpose: positive matrix for `ror`. Important symbols/config: standard 3-op ALU/shift pattern. Dependencies: rotate-right encoder and suffix parser. Integration role: symmetry coverage with other shift ops. Risks/study: none.

## `sources/binutils-gdb/gas/testsuite/gas/arc/rrc.s`
Purpose: positive 2-op matrix for `rrc`. Important symbols/config: reg/immediate/symbol, `.f`. Dependencies: rotate-right-through-carry parser. Integration role: 2-op instruction coverage. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/sbc.s`
Purpose: positive matrix for ARC `sbc`. Important symbols/config: standard 3-op coverage template. Dependencies: subtract-with-carry encoding and suffix support. Integration role: completes add/adc/sub/sbc family coverage. Risks/study: redundant intentionally.

## `sources/binutils-gdb/gas/testsuite/gas/arc/sda-relocs.s`
Purpose: ARC small-data-area relocation coverage on ARC700. Important symbols/config: `@a@sda` used with `add_s`, `ld_s`, `ldw_s`, `ldb_s`, normal and `.as` loads/stores, and `add gp,@a@sda`. Dependencies: all ARC SDA relocation kinds and immediate-range-specific variants. Integration role: linker/ABI-facing regression for SDA codegen. Risks/study: comments document intended relocation kind per instruction.

## `sources/binutils-gdb/gas/testsuite/gas/arc/sda-relocs2.s`
Purpose: HS-specific SDA relocation coverage for doubleword ops and short stores. Important symbols/config: `ldd/std`, `.as`, `ld_s/st_s` with `@b@sda`. Dependencies: HS backend SDA reloc variants. Integration role: extends SDA coverage to HS-only instructions. Risks/study: comments map forms to relocation classes.

## `sources/binutils-gdb/gas/testsuite/gas/arc/sexb.s`
Purpose: positive 2-op sign-extension opcode coverage. Important symbols/config: reg/immediate/symbol and `.f` variants. Dependencies: 2-op parser. Integration role: core opcode regression. Risks/study: same template as `sexw.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arc/sexw.s`
Purpose: positive 2-op sign-extension word coverage. Important symbols/config: same as `sexb.s`. Dependencies: parser/encoder for `sexw`. Integration role: simple opcode family coverage. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/shortlimm_a7.s`
Purpose: short-limm encoding acceptance on ARC700. Important symbols/config: `.cpu ARC700`, `add_s`, `cmp_s`, `mov_s` with `0x1000`. Dependencies: architecture-specific short-literal encoding support. Integration role: verifies ARC700 accepts these immediates in short forms. Risks/study: pairs with HS variant below.

## `sources/binutils-gdb/gas/testsuite/gas/arc/shortlimm_hs.s`
Purpose: short-limm encoding acceptance on HS with more operand permutations. Important symbols/config: `.cpu HS`, `add_s`, `cmp_s`, `mov_s`, conditional `mov_s.ne`. Dependencies: HS short-literal support and operand flexibility. Integration role: ensures HS backend supports broader short-limm forms than older cores. Risks/study: values `0x1000/0x1001` probe boundary handling.

## `sources/binutils-gdb/gas/testsuite/gas/arc/sleep.s`
Purpose: smoke test for `sleep` with immediate. Important symbols/config: `sleep 0x04` inside basic flow. Dependencies: opcode recognition and immediate operand parsing. Integration role: simple control instruction acceptance. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arc/st.s`
Purpose: store and auxiliary-store syntax coverage. Important symbols/config: `st/stb/st.a/stw.a`, absolute and symbol addresses, `.di` variants, local-label expression store, and `sr` forms to AUX regs/immediates. Dependencies: store addressing parser, symbol references, and `sr` syntax. Integration role: broad positive coverage for store-side addressing modes. Risks/study: mixes memory and AUX stores, so keep families separate when studying.

## `sources/binutils-gdb/gas/testsuite/gas/arc/sub.s`
Purpose: positive matrix for ARC `sub`. Important symbols/config: standard ALU coverage template. Dependencies: subtract encoder, limm selection, conditions, `.f`. Integration role: core baseline used alongside relax tests. Risks/study: compare with `relax-sub*` files.

## `sources/binutils-gdb/gas/testsuite/gas/arc/swi.s`
Purpose: smoke test for `swi`. Important symbols/config: `swi` between normal instructions. Dependencies: trap opcode recognition. Integration role: sanity check for software interrupt mnemonic. Risks/study: trivial.

## `sources/binutils-gdb/gas/testsuite/gas/arc/taux.s`
Purpose: extensive AUX register name coverage. Important symbols/config: many `lr r5,[name]` forms spanning core, cache, DSP, MPU, FP, timers, build config, etc. Dependencies: built-in AUX register name table. Integration role: ensures symbolic AUX names assemble to the right register numbers and remain recognized. Risks/study: mostly naming inventory; duplicates show alias support (`aux_dpfp1l`/`d1l`, etc.).

## `sources/binutils-gdb/gas/testsuite/gas/arc/textauxregister-1.s`
Purpose: `.extAuxRegister` definition coverage with large/negative numbers. Important symbols/config: user-defined `myreg1`, `myreg2`, then `lr` uses. Dependencies: extension pseudo-op, signed/immediate parsing, AUX name injection. Integration role: confirms custom AUX names become usable immediately. Risks/study: negative numeric definition is the interesting edge.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textauxregister.s`
Purpose: simpler custom AUX register test. Important symbols/config: `.extAuxRegister mlx/mly`, then `aex`, `lr`, `sr`. Dependencies: pseudo-op and AUX-instruction parser integration. Integration role: positive baseline for user-added AUX names. Risks/study: covers read/write operations, not just lookup.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textcondcode-err.s`
Purpose: negative `.extCondCode` argument validation. Important symbols/config: second argument `-12` with expected error. Dependencies: pseudo-op numeric bounds checking. Integration role: ensures extension definitions reject negative condition codes. Risks/study: direct diagnostic contract.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textcondcode.s`
Purpose: positive custom condition-code definition and use. Important symbols/config: `.extCondCode cctst/cstst`, then `add.cctst`/`add.cstst` alongside built-ins. Dependencies: condition namespace extension. Integration role: verifies custom codes coexist with standard suffixes. Risks/study: useful template for extension authors.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textcoreregister-err.s`
Purpose: negative `.extCoreRegister` argument validation. Important symbols/config: register number `-32` with expected error. Dependencies: pseudo-op bounds checks. Integration role: protects register-table integrity. Risks/study: diagnostic-only.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textcoreregister.s`
Purpose: positive custom core-register definition. Important symbols/config: `.extCoreRegister accX/accY`, used as dst/src in `add`. Dependencies: parser/register-table extension and shortcut capability flag. Integration role: validates custom core registers behave like built-ins in general instructions. Risks/study: good simple reference.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn-errors.s`
Purpose: invalid `.extInstruction` definition smoke test. Important symbols/config: one custom instruction with `SUFFIX_FLAG|SUFFIX_COND`, `SYNTAX_2OP`. Dependencies: pseudo-op validation for encoding/syntax combinations. Integration role: ensures bad extension declarations fail early. Risks/study: exact invalidity is not annotated here; companion stderr baseline would clarify.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn1op.s`
Purpose: custom instruction definition for NOP and 1-op syntaxes. Important symbols/config: `.extInstruction noop` and `myinsn`, then register, small/large immediate, symbol, and `@pcl` uses. Dependencies: extensible opcode parser plus relocation acceptance on custom instructions. Integration role: verifies custom 1-op syntax participates in normal operand parsing. Risks/study: `noop` confirms zero-operand custom mnemonics too.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn2op.s`
Purpose: custom 2-op instruction coverage. Important symbols/config: `.extInstruction myinsn ... SYNTAX_2OP`, then reg/immediate/symbol and `.f` forms. Dependencies: custom opcode plumbing into generic 2-op parser. Integration role: demonstrates extension instructions inherit standard operand-class behavior. Risks/study: mirrors many built-in opcode tests.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn2op01.s`
Purpose: custom 2-op instruction with implied immediate and condition+flag suffixes. Important symbols/config: `OP1_IMM_IMPLIED`, `.ne.f/.c.f/.nc.f`, large immediates. Dependencies: extension pseudo-op options affecting operand interpretation. Integration role: tests more advanced custom-instruction metadata. Risks/study: valuable for understanding extension declaration knobs.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn3op.s`
Purpose: custom 3-op instruction full matrix. Important symbols/config: `.extInstruction myinsn ... SYNTAX_3OP`, standard register/immediate/condition/flag combinations. Dependencies: custom instruction plumbing with generic 3-op parser. Integration role: regression for extensibility over the richest syntax class. Risks/study: effectively mirrors built-in ALU coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn_case.s`
Purpose: case-preservation/acceptance test for custom instruction names. Important symbols/config: `.cpu em`, `.extInstruction aes_qRoundF`, then use of mixed-case mnemonic. Dependencies: case handling in extension namespace. Integration role: ensures user-defined instruction names are not lowercased incorrectly or rejected. Risks/study: filename says “case”; that is the real edge.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsnxop.s`
Purpose: multiple custom instructions sharing encoding but different syntaxes. Important symbols/config: four `.extInstruction` definitions (`SYNTAX_3OP/2OP/1OP/NOP`) all at opcode `7,0x21`. Dependencies: syntax disambiguation by declared mnemonic, not encoding alone. Integration role: proves GAS can host several extension mnemonics over same bit pattern. Risks/study: important for extension API flexibility.

## `sources/binutils-gdb/gas/testsuite/gas/arc/textpseudoop.s`
Purpose: integration test for all ARC extension pseudo-ops together. Important symbols/config: custom instructions, custom core register `mlx`, custom cond code `tst`, custom AUX register `aux_test`, then actual use. Dependencies: `.extInstruction`, `.extCoreRegister`, `.extCondCode`, `.extAuxRegister`. Integration role: verifies extension namespaces interoperate in one translation unit. Risks/study: compact end-to-end extensibility example.

## `sources/binutils-gdb/gas/testsuite/gas/arc/tfpx.s`
Purpose: TFPX/DPFP register-name and opcode coverage. Important symbols/config: AUX register aliases `d1h/d1l/d2h/d2l`, then `dadd*`, `dexcl*`, `dmul*`, `dsub*`. Dependencies: double-precision FP extension and AUX alias tables. Integration role: checks uncommon instruction family and associated control registers. Risks/study: mostly disassembly/encoding smoke coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arc/tls-relocs.s`
Purpose: ARC TLS relocation syntax coverage. Important symbols/config: `.cpu HS`, `@tlsie`, `@tlsgd`, `@dtpoff`, `@tpoff`, and `.tls_gd_ld @.tdata\`bl @func@plt`. Dependencies: ARC TLS relocation emitters and special `.tls_gd_ld` pseudo-op. Integration role: linker/ABI-facing TLS regression. Risks/study: last line is the most specialized syntax and likely the main bug surface.

## `sources/binutils-gdb/gas/testsuite/gas/arc/tls-relocs1.s`
Purpose: TLS relocation addend and local-symbol resolution test. Important symbols/config: `.tbss` with global `a` and local `local_tls_var`, `@a@tpoff+48`, `@local_tls_var@dtpoff@.tbss`. Dependencies: TLS addend encoding and assembler-side local-TLS resolution. Integration role: ensures addends/section-qualified local relocs are emitted correctly. Risks/study: section-local resolution is the key edge.

## `sources/binutils-gdb/gas/testsuite/gas/arc/tls-relocs2.s`
Purpose: TLS local-symbol resolution with large offset/short form. Important symbols/config: `add_s r0,r0,@palette@dtpoff@.tbss+2048`, local `.tbss` symbol `palette`. Dependencies: assembler resolution of local TLS symbol plus range handling in short form. Integration role: checks whether assembler can resolve and fit a section-local TLS offset with addend. Risks/study: boundary-like `+2048` is intentional.

## `sources/binutils-gdb/gas/testsuite/gas/arc/warn.s`
Purpose: ARC-specific warning/error behavior test around delay slots and flags. Important symbols/config: `b.d foo`, `j.d foo` with expected flag mismatch on later line. Dependencies: delayed-control-flow validation and warning machinery. Integration role: ensures assembler surfaces misuse of `.d`/delay-slot forms. Risks/study: line order matters because following instruction fills slot.

## `sources/binutils-gdb/gas/testsuite/gas/arc/xor.s`
Purpose: positive matrix for ARC `xor`. Important symbols/config: standard ALU coverage template. Dependencies: logic-op encoding and suffix parsing. Integration role: generic regression coverage. Risks/study: none.

## `sources/binutils-gdb/gas/testsuite/gas/arm/abs12.s`
Purpose: ARM relocation/range test for 12-bit absolute offsets in `ldr`. Important symbols/config: references to `global` and `local` with `+12` and `+0x100000`. Dependencies: ARM literal/offset relocation handling for absolute expressions. Integration role: checks which symbol-plus-constant forms become relocations vs direct encodings. Risks/study: local label placement at end distinguishes defined/undefined symbol handling.

## `sources/binutils-gdb/gas/testsuite/gas/arm/add-shift-two.s`
Purpose: regression for shifted-register syntax on `add`. Important symbols/config: `.arch armv7-a`, unusual `add r5, r4, lsl r0` and normal four-operand shifted form. Dependencies: unified syntax parser and PR 20827 fix. Integration role: ensures two accepted shifted forms parse correctly. Risks/study: first line is the actual edge case.

## `sources/binutils-gdb/gas/testsuite/gas/arm/adds-thumb1-reloc-local-armv7-m.s`
Purpose: Thumb-1 relocation syntax test on ARMv7-M. Important symbols/config: `#:upper8_15:#bar`, `#:upper0_7:#bar`, `#:lower8_15:#bar`, `#:lower0_7:#bar`, large `.space`. Dependencies: Thumb-1 add-immediate relocation support. Integration role: verifies local symbol split-relocs under v7-M rules. Risks/study: spacing forces nontrivial relocation values.

## `sources/binutils-gdb/gas/testsuite/gas/arm/adds-thumb1-reloc-local.s`
Purpose: same Thumb-1 split-relocation test on ARMv6S-M. Important symbols/config: identical to previous but weaker arch. Dependencies: architecture gating for same relocation syntax. Integration role: ensures support across minimal Thumb-only targets. Risks/study: compare with v7-M variant for arch assumptions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/addsw-bad.s`
Purpose: bad Thumb immediate-encoding test for `subs/adds` on Cortex-A8. Important symbols/config: `.thumb`, unified syntax, `#0x496`. Dependencies: Thumb immediate encoding validator. Integration role: catches acceptance of values only valid in wider encodings. Risks/study: likely tied to “addsw” selection logic.

## `sources/binutils-gdb/gas/testsuite/gas/arm/addthumb2err.s`
Purpose: negative Thumb-2 operand restrictions for `add/sub` with SP and shifted register. Important symbols/config: many `add/adds/sub/subs sp,sp,r0,<shift>` forms. Dependencies: Thumb-2 decoder constraints for SP-special forms. Integration role: ensures assembler rejects unsupported shift modes/operand combinations. Risks/study: exhaustive by shift kind, including `RRX`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/adr-invalid.s`
Purpose: invalid `adr/adrl` symbol resolution test. Important symbols/config: references to `var` and undefined `undefinedvar`, separate `.data` definition. Dependencies: pseudo-op expansion and undefined-symbol diagnostics. Integration role: checks local defined vs undefined label handling for address pseudos. Risks/study: compare with valid `adr.s`/`adrl.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/adr.s`
Purpose: `ADR` pseudo-op range/condition test. Important symbols/config: `adrhi pc, . - 0x2ffffff8`. Dependencies: pseudo-op lowering and large negative PC-relative computation. Integration role: exercises rare destination `pc` plus condition code on ADR. Risks/study: edge is range/encoding selection, not control flow.

## `sources/binutils-gdb/gas/testsuite/gas/arm/adrl.s`
Purpose: `ADRL` pseudo-op expansion over long distances and local/global labels. Important symbols/config: multiple forward/backward refs `1b/1f/2b/2f`, `adrEQl`, symbol `X`, large `.space`. Dependencies: multi-instruction address pseudo expansion and label arithmetic. Integration role: regression for long-range address materialization. Risks/study: spacing is crafted to force wide expansions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/align.s`
Purpose: `.p2align` behavior across Thumb and ARM code sections. Important symbols/config: mode switches and alignments 4/3/5 around `mov`. Dependencies: padding/fill generation and mapping-symbol correctness. Integration role: ensures alignment works consistently after mode changes. Risks/study: useful for studying how GAS inserts padding in mixed-mode files.

## `sources/binutils-gdb/gas/testsuite/gas/arm/align64.s`
Purpose: `.p2align` with max-skip parameter `63`. Important symbols/config: Thumb then ARM code, `.p2align 6,,63`. Dependencies: alignment directive’s optional fill/max-skip semantics. Integration role: tests boundary behavior when requested alignment may require large padding. Risks/study: whether alignment happens depends on max-skip rule.

## `sources/binutils-gdb/gas/testsuite/gas/arm/any-armv8m.s`
Purpose: generic Armv8-M TT instruction acceptance. Important symbols/config: `tt` and `ttt` on low/high registers. Dependencies: target auto-selection or permissive parser for these mnemonics. Integration role: architecture-attribute autodetection coverage. Risks/study: very small but hits v8-M-specific system-like ops.

## `sources/binutils-gdb/gas/testsuite/gas/arm/any-idiv.s`
Purpose: generic Thumb `udiv` acceptance test. Important symbols/config: unified Thumb `udiv r0,r1,r2`. Dependencies: auto-enabling or instruction-selection for IDIV-capable targets. Integration role: small smoke test often used with target-matching harness. Risks/study: exact arch assumptions come from testsuite driver.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch4t.s`
Purpose: ARMv4T instruction-set coverage. Important symbols/config: `bx/bxeq`, halfword/signed byte load/store families, `msr` CPSR/SPSR field writes. Dependencies: ARMv4T opcode set and older syntax aliases. Integration role: regression corpus for pre-v5T features and addressing forms. Risks/study: comments mention a.out padding; otherwise this is historical ISA coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch5tej.s`
Purpose: ARMv5TEJ coverage. Important symbols/config: `bxj` variants and `bkpt` with/without immediate. Dependencies: Jazelle-related opcode support and GAS extension allowing argumentless `bkpt`. Integration role: checks v5TEJ-only instructions plus GNU syntax extension. Risks/study: `bkpt` no-arg acceptance is explicitly called out.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch6zk.s`
Purpose: ARMv6K/ZK instruction coverage. Important symbols/config: `clrex`, `ldrex*`/`strex*`, `sev/wfe/wfi/yield`, `nop {imm}`, and `smc`. Dependencies: v6K exclusive-access and v6Z security instruction encoders. Integration role: broad v6 extension regression. Risks/study: includes conditional variants and 32-byte alignment for arm-aout.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch7.s`
Purpose: ARMv7/v7-M instruction coverage across ARM and Thumb. Important symbols/config: `pli`, barrier ops, `sdiv/udiv`, many `mrs/msr` special-register forms, `svc`. Dependencies: architecture switches `.arch armv7r` then `.arch armv7m`, ARM/Thumb mode changes, system register name parsing. Integration role: high-value coverage for v7-era instruction and system register additions. Risks/study: mixed-architecture file; treat each mode block separately.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch7ar-mp.s`
Purpose: ARMv7-A/R MP extension coverage for `pldw`. Important symbols/config: ARM and Thumb forms with register, immediate, negative, PC-relative, and shifted-register addressing. Dependencies: MP extension opcode availability and address-mode parser. Integration role: verifies prefetch-for-write syntax across modes. Risks/study: negative range differs between ARM and Thumb.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch7em.s`
Purpose: ARMv7E-M DSP/media/saturation coverage. Important symbols/config: `pkh*`, packed add/sub families, multiply-accumulate families, `ssat16/usat16`, byte/halfword extend ops. Dependencies: v7E-M DSP extension and register constraint handling. Integration role: comprehensive positive corpus for v7E-M scalar DSP instructions. Risks/study: many families reuse operand validators; file is broad rather than deep per instruction.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch7m-bad.s`
Purpose: invalid ARMv7-M control instruction forms. Important symbols/config: `cpsie a`, `cpsie i,#0x10`, `cps #0x10`. Dependencies: v7-M privilege/control parser and operand legality checks. Integration role: rejects control modes not valid on M-profile. Risks/study: small but architecture-policy focused.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv6.s`
Purpose: large ARMv6 ISA coverage file. Important symbols/config: `cps`, `ldrex/strex`, `pkh*`, packed arithmetic, `rev*`, `rfe`, `srs`, saturates, byte/halfword extend families, and many conditional forms. Dependencies: ARMv6 opcode set, condition handling, and pseudo compatibility. Integration role: major regression corpus for v6 additions. Risks/study: file is dense; comments only highlight a few noteworthy cases.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv6m.s`
Purpose: ARMv6-M Thumb coverage. Important symbols/config: `msr/mrs` M-profile regs, `yield/wfe/wfi/sev`, barriers, basic ALU. Dependencies: v6-M system instruction set. Integration role: ensures low-end M-profile parsing works. Risks/study: minimal but architecture-specific.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv6s-m.s`
Purpose: ARMv6S-M smoke test. Important symbols/config: `svc #0`, `nop`. Dependencies: v6S-M arch selection and basic Thumb encoding. Integration role: confirms minimal profile acceptance. Risks/study: trivial.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv6t2-1.s`
Purpose: small v6T2 instruction availability test. Important symbols/config: `yield/wfe/wfi/sev`. Dependencies: v6T2 extension gating. Integration role: verifies these mnemonics assemble without explicit broader arch. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv6t2-bad.s`
Purpose: extensive negative test for ARMv6T2 bitfield, movw/movt, ld/st, and `movs` constraints. Important symbols/config: invalid PC usage, bad bit ranges, invalid immediates, writeback hazards, and PR-specific regressions. Dependencies: parser and semantic validator for new v6T2 ops. Integration role: high-signal error corpus. Risks/study: comments explain each rejected class; use them as spec summary.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv6t2.s`
Purpose: positive ARMv6T2 coverage. Important symbols/config: `bfi/bfc/sbfx/ubfx`, `rbit`, `mls`, `movw/movt`, unprivileged loads/stores. Dependencies: v6T2 opcode tables and writeback/condition handling. Integration role: acceptance complement to the previous negative file. Risks/study: comments identify places where warnings should be suppressed.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8_1m-pac-msr.s`
Purpose: M-profile PAC system-register naming coverage. Important symbols/config: macro `rw_sys_reg`, many `msr/mrs` accesses to `pac_key_*` and `_ns` registers in lower/upper case, `r0`/`r9`. Dependencies: Armv8.1-M PAC system register tables and case-insensitive parsing. Integration role: validates both read/write names and aliases. Risks/study: file is almost pure namespace coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m-cmse-main.s`
Purpose: ARMv8-M Mainline CMSE-main instruction coverage. Important symbols/config: `vlldm`, `vlstm`, conditional `blxns/bxns`, and `tta/ttat` in IT blocks. Dependencies: CMSE instruction set plus IT interaction. Integration role: ensures secure gateway/non-secure branch mnemonics work in conditional Thumb contexts. Risks/study: IT wrapping is part of the test surface.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m-cmse-msr.s`
Purpose: CMSE special-register namespace coverage for `mrs/msr`. Important symbols/config: MSP/PSP/MSPLIM/PSPLIM/PRIMASK/BASEPRI/FAULTMASK/CONTROL and `_NS` variants in mixed case, plus `SP_NS`. Dependencies: Armv8-M secure/non-secure register aliases. Integration role: validates parser tables for both directions. Risks/study: exhaustive name inventory; semantics are secondary.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m-cmse.s`
Purpose: base CMSE instruction coverage. Important symbols/config: `sg`, `blxns`, `bxns`, `tta`, `ttat` with low/high regs. Dependencies: CMSE extension opcode table. Integration role: baseline positive assembly test before more complex IT/system-register variants. Risks/study: tiny but representative.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m.s`
Purpose: broad Armv8-M instruction coverage. Important symbols/config: TT ops, `movw/mov/mov.w/movt`, `cbz/cbnz`, wide branch, divide, exclusive loads/stores, load-acquire/store-release families. Dependencies: Thumb-2 M-profile v8-M opcode tables. Integration role: major acceptance corpus for baseline v8-M features. Risks/study: comments note accepted immediate encodings for `mov`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m_1m-cmse-main-bad.s`
Purpose: negative Armv8.1-M CMSE-main/VFP register-list and system-register access tests. Important symbols/config: invalid `clrm`, `vscclrm`, `vldr/vstr` with bad system regs or immediates. Dependencies: parser/validator for new register-list and special-load/store forms. Integration role: ensures strict operand legality. Risks/study: comments classify each rejected pattern.

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m_1m-cmse-main.s`
Purpose: positive counterpart for Armv8.1-M CMSE-main features. Important symbols/config: legal `clrm`, `vscclrm`, `vldr/vstr` with `FPSCR`, `VPR`, `P0`, `FPCXTNS/FPCXTS`, immediate/pre/post-index forms, mixed case, conditional forms. Dependencies: special register namespaces and new VFP/system transfer syntax. Integration role: acceptance corpus for recently added M-profile secure/VFP register features. Risks/study: mixed-case coverage is deliberate.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-idiv-bad.s`
Purpose: negative test that `sdiv` is unavailable without IDIV extension. Important symbols/config: plain `.arm` `sdiv r0,r0,r0`. Dependencies: architecture/extension gating. Integration role: ensures assembler does not silently accept IDIV on insufficient targets. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-idiv.s`
Purpose: positive IDIV extension coverage via different enablement methods. Important symbols/config: `.arch armv7-a` + `.arch_extension idiv`, then `.cpu cortex-a15`/`.cpu cortex-r5`. Dependencies: extension add/reset logic and CPU feature tables. Integration role: checks all enablement paths accept `udiv/sdiv`. Risks/study: concise feature-configuration reference.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-auto-2.s`
Purpose: auto-IT generation regression. Important symbols/config: Thumb unified syntax, initial `subs`, four `stmge`, then `bgt`. Dependencies: assembler auto-insertion of IT blocks. Integration role: checks contiguous conditional instructions are grouped, but branch should not start a new IT block. Risks/study: comments explain intended grouping precisely.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-auto-3.s`
Purpose: auto-IT generation across section boundaries. Important symbols/config: conditional `addeq` in `.text.one`, `.data`, then another `addeq` in `.text.two`. Dependencies: IT state reset on section change. Integration role: prevents assembler from spanning auto-IT blocks across non-code sections. Risks/study: section switches are the real test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-auto.s`
Purpose: extensive auto-IT generation behavior test. Important symbols/config: mixed conditional instructions, labels, explicit IT blocks, branches, wide/narrow instructions, and comments describing expected IT grouping. Dependencies: Thumb unified-syntax auto-IT algorithm. Integration role: high-value regression corpus for conditional instruction clustering. Risks/study: comments are essential; they encode expected automatic IT segmentation.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-bad-2.s`
Purpose: negative IT-block behavior around section changes. Important symbols/config: explicit `itt eq`, section switch, `itt ne` in second section. Dependencies: IT state tracking and section legality checks. Integration role: ensures malformed/incomplete IT contexts are diagnosed. Risks/study: likely about dangling IT in first section.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-bad-3.s`
Purpose: negative implicit IT/conditional usage on unsupported arch. Important symbols/config: `.arch armv6`, Thumb `moveq/movne` using high regs. Dependencies: conditional Thumb instruction restrictions and lack of IT on older arch. Integration role: ensures assembler rejects unsupported conditionals in Thumb on v6. Risks/study: both condition handling and high-reg form matter.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-bad.s`
Purpose: negative explicit IT misuse test. Important symbols/config: `it ne` followed by `moveq`, then stray `movgt`. Dependencies: IT condition matching and block termination rules. Integration role: catches inconsistent condition suffixes relative to IT state. Risks/study: small but canonical bad-IT example.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it.s`
Purpose: acceptance of `IT` in ARM mode on old arch. Important symbols/config: `.arch armv4`, ARM-mode `it eq`, `moveq`. Dependencies: unified syntax handling allowing IT even in ARM mode for assembler compatibility. Integration role: regression for parser permissiveness. Risks/study: counterintuitive because IT is Thumb-only architecturally; this is syntax acceptance oriented.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm3-bad.s`
Purpose: negative legacy `swp` constraints test. Important symbols/config: bad uses with identical base/dest regs. Dependencies: ARMv3 `swp` unpredictability/legality checks. Integration role: ensures assembler diagnoses invalid operand aliasing. Risks/study: tiny historical ISA edge case.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm3.s`
Purpose: positive ARMv3 swap coverage. Important symbols/config: `swp`, `swpb`, conditional `swpgeb`. Dependencies: old ARM opcode support and condition suffixes. Integration role: regression for very old architecture support. Risks/study: historical only.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm6.s`
Purpose: ARM6 PSR access syntax coverage. Important symbols/config: `mrs`/`msr` to lowercase and uppercase `cpsr/spsr`, flag/all subsets, immediates. Dependencies: legacy PSR parser and case-insensitive names. Integration role: baseline for status-register syntax. Risks/study: small but foundational.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm7-bad.s`
Purpose: invalid `cbnz` use in ARM and Thumb state test. Important symbols/config: `.cpu cortex-a8`, `cbnz r0,.+6` in ARM then Thumb. Dependencies: state-specific opcode availability and range rules. Integration role: ensures ARM-state rejection and possibly Thumb-distance validation. Risks/study: small regression.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm7dm.s`
Purpose: ARM7DM long multiply and MSR coverage. Important symbols/config: `smull/umull/smlal/umlal` with conditions and flags, plus `msr CPSR_x,#0`. Dependencies: ARM7DM opcode set and updated ARM ARM allowance for CPSR_x immediate. Integration role: regression for multiply family and one historically disputed MSR case. Risks/study: comment documents spec change.

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm7t.s`
Purpose: ARM7T halfword/signed-load/store and literal syntax coverage. Important symbols/config: `ldrh/strh/ldrsb/ldrsh` with many addressing modes, conditional aliases, literals like `=0xFF00`, `.ltorg`. Dependencies: ARM7T halfword instruction encodings and literal-pool generation. Integration role: strong coverage for early halfword support. Risks/study: good reference for pre-unified syntax variations.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv1-bad.s`
Purpose: invalid ARMv1 syntax/feature use. Important symbols/config: illegal `str =imm`, `ldr {r1}`, `cmpl`, `strh`, and bad block-transfer forms. Dependencies: strict old-ISA feature gating and syntax validation. Integration role: ensures unsupported later features are rejected on ARMv1. Risks/study: comments identify the one valid contrast case.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv1.s`
Purpose: large ARMv1 baseline ISA coverage. Important symbols/config: classic data-processing ops, `swi`, basic loads/stores, full set of block-transfer addressing aliases. Dependencies: oldest ARM opcode table and legacy aliases like `tstp/teqp/cmpp`. Integration role: regression corpus for historical ISA support and alias parsing. Risks/study: valuable for seeing pre-Thumb/pre-halfword ARM syntax breadth.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv7-a+idiv.s`
Purpose: explicit `.arch_extension idiv` acceptance in ARM and Thumb. Important symbols/config: `udiv/sdiv` in both states. Dependencies: extension gating and mode support. Integration role: concise positive counterpart to IDIV negatives. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv7-a+virt.s`
Purpose: virtualization extension coverage. Important symbols/config: `hvc`, `eret`, and extensive `mrs/msr` banked register names (`R8_usr`, `SP_hyp`, `ELR_hyp`, etc.) in ARM and Thumb. Dependencies: banked-register namespace tables and virtualization opcode support. Integration role: ABI/tooling-relevant because these names map to special encodings. Risks/study: long inventory but mostly namespace coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv7e-m+fpv5-d16.s`
Purpose: Thumb FPv5-D16 feature coverage on v7E-M. Important symbols/config: `vsel*`, `vmaxnm/vminnm`, rounding/convert ops, half-precision conversions on s/d registers. Dependencies: FPv5-D16 opcode table and register-range validation. Integration role: acceptance corpus for M-profile FPv5 with double precision. Risks/study: compare with SP-only variant below.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv7e-m+fpv5-sp-d16.s`
Purpose: SP-only FPv5 coverage on v7E-M. Important symbols/config: same families as previous but only single-precision forms. Dependencies: FPv5-SP-D16 feature subset. Integration role: ensures DP-only instructions are absent while SP ones remain. Risks/study: subset distinction is the point.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-2-fp16-scalar-bad.s`
Purpose: extensive negative test for ARMv8.2 FP16 scalar instructions. Important symbols/config: macros generating conditional forms, invalid `vldr.16` offsets, bad `vcvt` immediates, and illegal conditionalized FP16 scalar ops. Dependencies: FP16 scalar parser, immediate bounds, and condition-code restrictions in ARM/Thumb. Integration role: strong regression suite for new FP16 syntax validation. Risks/study: macros compactly encode many forbidden conditional combinations.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-2-fp16-scalar.s`
Purpose: positive ARMv8.2 FP16 scalar instruction coverage. Important symbols/config: macros generating arithmetic, compare, select, convert, rounding, move, literal load/store forms with `.f16`. Dependencies: FP16 scalar opcode table, immediate formats, and `vldr.16/vstr.16`. Integration role: acceptance corpus for scalar FP16 syntax and encoding. Risks/study: macro structure shows supported operation classes clearly.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-2-fp16-simd.s`
Purpose: positive ARMv8.2 FP16 SIMD/Neon coverage. Important symbols/config: many macros covering dyadic ops, abs/neg, compares, add/sub, `vfma/vfms`, vrint, reciprocal, step, conversion, scalar-lane multiply/mac. Dependencies: Neon FP16 vector/scalar-by-lane encoders. Integration role: comprehensive acceptance corpus for FP16 SIMD support. Risks/study: macro taxonomy mirrors encoding classes; reading macros is most efficient.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-a+crypto.s`
Purpose: ARMv8-A Crypto extension coverage in ARM and Thumb. Important symbols/config: `vmull.p64`, AES (`aese/aesd/aesmc/aesimc`), SHA1/SHA256 ops on multiple q-registers. Dependencies: crypto extension opcode tables across both states. Integration role: acceptance corpus for cryptographic SIMD instructions. Risks/study: register variety mainly ensures full field encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-a+pan.s`
Purpose: PAN extension coverage. Important symbols/config: `setpan #0/#1` in ARM and Thumb. Dependencies: PAN opcode availability. Integration role: tiny positive test for one new system instruction. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-a+rdma.s`
Purpose: ARMv8.1 RDM/RDMA extension coverage. Important symbols/config: macros generate `vqrdmlah/vqrdmlsh` vector and scalar-lane forms in ARM and Thumb. Dependencies: RDM opcode tables and lane-index parsing. Integration role: positive regression for dot-product-like rounding multiply-accumulate instructions. Risks/study: macro splits s16 vs s32 lane counts.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar+fp.s`
Purpose: ARMv8-R/A FP extension coverage in ARM and Thumb. Important symbols/config: `vsel*`, `vmaxnm/vminnm`, `vcvt*`, `vrint*`, FP16 convert ops, and `vmrs/vmsr MVFR2`. Dependencies: FP ARMv8 extension and new system register names. Integration role: acceptance corpus for ARMv8-R/A FP features. Risks/study: ARM block uses `vrintreq`; Thumb uses `vrintr`, so state-specific accepted mnemonics matter.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar+simd.s`
Purpose: ARMv8-R/A SIMD extension coverage. Important symbols/config: `vmaxnm/vminnm`, `vcvt[a/n/p/m]`, `vrint[a/n/m/p/x/z]` on d/q regs in ARM and Thumb. Dependencies: advanced SIMD extension for ARMv8-R/A. Integration role: positive corpus for new vector floating-point operations. Risks/study: register range variety is deliberate.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar-bad.s`
Purpose: negative ARMv8-A/R system/memory-instruction validation. Important symbols/config: deprecated `swp`, bad `mcr/mrc`, `setend`, invalid `hlt` immediates/conditions, invalid `stl/stlex*/lda/ldaex*` use of `pc`/bad regs in ARM and Thumb. Dependencies: ARMv8 deprecations, memory-ordering op constraints, state-specific `hlt`. Integration role: strong negative coverage for new acquire/release instruction rules. Risks/study: comments group rejected families clearly.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar-barrier.s`
Purpose: new ARMv8 acquire-load barrier operand acceptance. Important symbols/config: `dsb/dmb ld/ishld/nshld/oshld` in lower/upper case. Dependencies: barrier-qualifier parser. Integration role: ensures newer barrier domain keywords are accepted. Risks/study: case-insensitivity is explicitly covered.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar-it-bad.s`
Purpose: deprecation/warning coverage for IT blocks on ARMv8-A/R Thumb. Important symbols/config: wide instructions in IT, multi-instruction IT blocks, auto-generated IT blocks, deprecated 16-bit instructions inside IT, SP/PC add/sub cases. Dependencies: deprecation warning logic, auto-IT, Thumb encoding classification. Integration role: policy-level regression beyond pure legality. Risks/study: comments describe which patterns should warn vs remain valid.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar.s`
Purpose: broad ARMv8-A/R instruction coverage. Important symbols/config: `sevl`, `hlt`, `dcps1/2/3`, acquire/release loads/stores (`stl*`, `lda*`, `stlex*`, `ldaex*`) in ARM and Thumb. Dependencies: ARMv8 opcode tables and state-specific immediate ranges. Integration role: acceptance baseline complementing bad/deprecation files. Risks/study: register choices probe high-reg and pair encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-bf-bad.s`
Purpose: negative Armv8.1-M branch-future (`bf`) operand-range test. Important symbols/config: invalid evenness/range for operand 0 and signed range for operand 1. Dependencies: new branch encoding validator. Integration role: ensures strict immediate constraints. Risks/study: comments define field widths succinctly.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-bf-exchange-bad.s`
Purpose: negative `bfx/bflx` exchange form test. Important symbols/config: invalid first operand range/evenness and forbidden `SP/PC` source regs. Dependencies: branch-exchange future instruction validator. Integration role: rejects malformed control-flow exchange syntax. Risks/study: comments give spec summary.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-bf-exchange.s`
Purpose: positive `bfx/bflx` branch-exchange coverage. Important symbols/config: labels `.LB1/.LB2`, register operands `r5/r3`. Dependencies: Armv8.1-M low-overhead/control-flow extension. Integration role: acceptance baseline for exchange variants. Risks/study: branch labels demonstrate relocation handling too.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-bf-rel.s`
Purpose: relocation-form test for `bf`. Important symbols/config: `bf 2, .target`. Dependencies: new branch relocation and immediate-label mix parsing. Integration role: verifies symbolic target accepted in second operand slot. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-bf.s`
Purpose: positive `bf` coverage with immediate and label operands. Important symbols/config: `bf 2,6` and label-to-label form. Dependencies: branch-future immediate encoding and relocation handling. Integration role: acceptance baseline for new control instruction. Risks/study: simple but enough to hit both numeric and symbolic paths.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-bfcsel.s`
Purpose: positive `bfcsel` coverage. Important symbols/config: three labels and condition `eq`. Dependencies: new conditional branch-select encoding. Integration role: ensures parser handles multi-label operand ordering. Risks/study: structured to resemble control-flow use.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-bfl-bad.s`
Purpose: negative `bfl` operand-range test. Important symbols/config: invalid evenness/range for first operand and signed 19-bit range for second. Dependencies: new branch-future-link validator. Integration role: complements `bf-bad.s`. Risks/study: filename typo in comments (`bf`) but intent is clear.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-bfl-rel.s`
Purpose: relocation-form test for `bfl`. Important symbols/config: `bfl 2, .target`. Dependencies: symbolic target handling for branch-future-link. Integration role: small ABI-level relocation check. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-bfl.s`
Purpose: positive `bfl` coverage. Important symbols/config: immediate and label target forms. Dependencies: encoding/relocation for branch-future-link. Integration role: acceptance baseline. Risks/study: parallels `bf.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-cond-bad.s`
Purpose: negative conditional-select pseudo family test. Important symbols/config: bad `cset` arity, illegal `sp/pc`, IT-block misuse around `csinc/csinv/csneg`. Dependencies: Armv8.1-M conditional select instruction validation. Integration role: ensures pseudo-like forms obey operand and IT rules. Risks/study: comments absent, but bad register choices signal intent.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-cond.s`
Purpose: positive conditional-select family coverage. Important symbols/config: `cset/csetm/cinc/cinv/cneg/csinc/csinv/csneg`, including `zr` pseudo-register. Dependencies: Armv8.1-M conditional select encoders and pseudo-register handling. Integration role: acceptance corpus for new scalar conditional instructions. Risks/study: `zr` support is notable.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-fpcxt-reg.s`
Purpose: FPCXT register alias coverage across multiple syntaxes. Important symbols/config: `vstr/vldr`, `vmrs/vmsr` with `FPCXTNS/FPCXTS` and `_NS/_S` spellings in mixed case. Dependencies: special VFP context register namespace tables. Integration role: validates alias normalization across transfer instructions. Risks/study: naming coverage dominates.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-fpu-mve-1.s`
Purpose: feature-combination smoke test with MVE and SP-only FPU. Important symbols/config: `.arch armv8.1-m.main`, `.arch_extension mve`, `.fpu fpv5-sp-d16`, `vadd.i32`. Dependencies: coexistence of MVE and SP FPU config. Integration role: proves integer MVE remains available with SP-only FPU. Risks/study: tiny configuration test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-fpu-mve-2.s`
Purpose: feature-combination test with MVE and DP FPU. Important symbols/config: same setup but `.fpu fpv5-d16`, plus `vadd.f64`. Dependencies: combined MVE + DP floating support. Integration role: checks DP SIMD/VFP op acceptance under combined config. Risks/study: contrast with previous file.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-loloop-bad.s`
Purpose: negative low-overhead loop instruction test. Important symbols/config: `wls`, bad `dls lr,pc`, invalid `le` operands and out-of-range immediates. Dependencies: low-overhead loop validator. Integration role: rejects malformed loop setup/ending forms. Risks/study: comments absent but bad operands are obvious.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-loloop.s`
Purpose: positive low-overhead loop coverage. Important symbols/config: label `.Lstart`, `wls`, `dls`, `le` with labels and negative immediates. Dependencies: Armv8.1-M low-overhead loop encodings. Integration role: acceptance baseline for loop instructions. Risks/study: label/immediate `le` forms are both exercised.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-pacbti-bad.s`
Purpose: negative PACBTI-M operand validation. Important symbols/config: `bti`, bad `pacbti/aut/pac` using non-`r12/lr/sp` combinations. Dependencies: PACBTI-M instruction validator. Integration role: ensures strict register-role enforcement. Risks/study: tiny but security-extension specific.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-pacbti.s`
Purpose: positive PACBTI-M coverage. Important symbols/config: `bti`, `pacbti`, `aut`, `pac`, `bxaut`, `autg`, `pacg`. Dependencies: PACBTI-M opcode support and operand-role parsing. Integration role: acceptance corpus for M-profile pointer-auth/BTI ops. Risks/study: distinguishes stack-auth vs generic forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-spec-reg.s`
Purpose: special-register transfer coverage for Armv8.1-M FP/security regs. Important symbols/config: `vmrs/vmsr` with `FPSCR`, `FPSCR_nzcvqc`, `VPR`, `P0`, `FPCXT_NS`, `FPCXT_S`. Dependencies: VFP/system register name parsing. Integration role: complements vldr/vstr-based special-register tests. Risks/study: mostly namespace validation.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_2-a-fp16-illegal.s`
Purpose: negative FP16 fused-mac lane addressing test. Important symbols/config: illegal scalar base regs (`s16`, `d8`) and out-of-range lane indices for `vfmal/vfmsl`. Dependencies: Armv8.2-A FP16 lane-selection validator. Integration role: ensures strict lane/base register bounds. Risks/study: very focused.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_2-a-fp16.s`
Purpose: positive Armv8.2-A FP16 fused multiply-add long coverage. Important symbols/config: macros generate `vfmal.f16`/`vfmsl.f16` on d/q forms with scalar lanes. Dependencies: FP16 vector-lane encodings. Integration role: acceptance corpus for these newer FP16 long forms. Risks/study: macros intentionally vary low/high register numbers and lane selections.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_2-a.s`
Purpose: ARMv8.2-A RAS instruction and system-register coverage. Important symbols/config: `esb` in ARM/Thumb and macro-generated `mrc/mcr` accesses to many `p15` system registers. Dependencies: RAS extension opcode and cp15 register decode tables. Integration role: validates both instruction mnemonic and coprocessor register namespace additions. Risks/study: macro parameterization documents opcode fields.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-fp-bad.s`
Purpose: negative `vjcvt` form validation. Important symbols/config: bad destination/register-type combinations and wrong suffixes. Dependencies: Armv8.3-A FP conversion instruction validator. Integration role: ensures assembler accepts only `vjcvt.s32.f64 sX,dY`. Risks/study: tightly scoped.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-fp.s`
Purpose: positive `vjcvt` coverage. Important symbols/config: ARM and Thumb `vjcvt.s32.f64`, conditional `vjcvtal`. Dependencies: Armv8.3-A FP instruction support. Integration role: acceptance baseline. Risks/study: small.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-simd-bad.s`
Purpose: negative complex-arithmetic SIMD test. Important symbols/config: invalid `vcadd/vcmla` type/angle combos, wrong scalar-lane sources, wrong register classes in ARM and Thumb. Dependencies: Armv8.3-A SIMD complex-op validator. Integration role: rejects unsupported element sizes, rotations, and lane sources. Risks/study: very focused on operand typing.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-simd.s`
Purpose: positive complex SIMD arithmetic coverage. Important symbols/config: `vcadd.f16/f32`, `vcmla.f16/f32` with full angle set and scalar-lane forms, in ARM and Thumb. Dependencies: Armv8.3-A complex-number SIMD encoders. Integration role: acceptance corpus complementing the previous bad file. Risks/study: angle values are the main field under test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8a-automatic-hlt.s`
Purpose: automatic feature selection test for `hlt`, `stlexd`, `sevl` in Thumb. Important symbols/config: no explicit `.arch`. Dependencies: GAS auto-enabling of required ARMv8 features from mnemonic use. Integration role: verifies instruction-driven architecture promotion. Risks/study: the mixture of mnemonics may drive multiple feature bits.

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8a-automatic-lda.s`
Purpose: automatic feature selection test for acquire/release ops. Important symbols/config: `lda`, `stl` in Thumb unified syntax. Dependencies: feature autodetection for ARMv8 memory-ordering instructions. Integration role: similar to previous but focused on LDA/STL. Risks/study: tiny configuration test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-abi-hardfp-use-0.s`
Purpose: explicit EABI attribute emission test. Important symbols/config: `.cpu cortex-m7`, `.fpu fpv5-d16`, `.eabi_attribute 27,0`. Dependencies: ARM EABI attribute encoder. Integration role: verifies `Tag_ABI_HardFP_use` payload `0`. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-abi-hardfp-use-1.s`
Purpose: same EABI attribute test with value `1`. Important symbols/config: `.fpu fpv5-sp-d16`. Dependencies: EABI attribute emission. Integration role: payload-variation coverage. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-abi-hardfp-use-2.s`
Purpose: same with value `2`. Important symbols/config: `.fpu fpv5-d16`. Dependencies: EABI attribute emission. Integration role: payload coverage. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-abi-hardfp-use-3.s`
Purpose: same with value `3`. Important symbols/config: `.eabi_attribute 27,3`. Dependencies: EABI attribute emission. Integration role: final enumerant coverage. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-any-armv4t.s`
Purpose: attribute auto-detection from instruction use. Important symbols/config: `bx lr`. Dependencies: ARM attribute inference that `bx` implies Thumb-capable architecture. Integration role: checks emitted architecture attributes without explicit `.arch`. Risks/study: one-instruction inference test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-any-thumbv6.s`
Purpose: Thumb attribute auto-detection. Important symbols/config: `.thumb`, `cpy r0,r1`. Dependencies: instruction-driven minimum-arch inference. Integration role: checks Thumb v6 attribution from opcode use. Risks/study: small.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-arch-assumption.s`
Purpose: architecture assumption/default attribute test. Important symbols/config: Thumb loop with `cmp/beq`. Dependencies: default arch inference when only common instructions are used. Integration role: catches changes in baseline attribute emission. Risks/study: low-signal source, high-signal expected metadata.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-cpu-directive.s`
Purpose: `.cpu` directive to attribute mapping smoke test. Important symbols/config: `.cpu cortex-a8`. Dependencies: CPU-to-EABI-attribute mapping. Integration role: simple metadata test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-empty-string.s`
Purpose: malformed/raw attributes-section parsing test with empty string payload. Important symbols/config: manual `.XXX.attributes` section, vendor `"aeabi"`, tag `4`, empty string. Dependencies: assembler/pass-through handling of raw attribute sections. Integration role: tests objcopy/reader robustness for unusual but syntactically valid attribute payloads. Risks/study: low-level binary layout matters more than assembly semantics.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-names.s`
Purpose: symbolic `.eabi_attribute` name coverage. Important symbols/config: large inventory of named tags with integer/string values. Dependencies: symbolic tag-name parser and attribute encoder. Integration role: reference corpus for ARM EABI attribute vocabulary. Risks/study: high namespace coverage; good lookup file.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-non-null-terminated-string.s`
Purpose: malformed raw attributes-section test with unterminated string. Important symbols/config: manual `.XXX.attributes` section and raw bytes `'a','b','c'` instead of NUL string. Dependencies: low-level attribute parser robustness. Integration role: negative/tooling edge case around attribute string termination. Risks/study: binary layout is deliberate.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-order.s`
Purpose: attribute ordering test. Important symbols/config: `.cpu arm7tdmi` plus tags 63, `Tag_nodefaults`, `Tag_also_compatible_with`, `Tag_T2EE_use`, `Tag_conformance`, `Tag_Virtualization_use`. Dependencies: attribute sorting/emission order logic. Integration role: ensures serialized attributes follow ABI-required ordering. Risks/study: comment states exact intent.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-override-cpu-directive.s`
Purpose: explicit attribute override test. Important symbols/config: `.cpu arm7tdmi` but custom `Tag_CPU_name`, `Tag_CPU_arch`, `Tag_ARM_ISA_use`, `Tag_THUMB_ISA_use`. Dependencies: precedence of explicit attributes over inferred `.cpu` defaults. Integration role: verifies manual attributes can replace auto-generated values. Risks/study: metadata-only.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-override-mcpu.s`
Purpose: source `.cpu`/`.fpu` interaction with external `--mcpu`. Important symbols/config: `.cpu arm7tdmi`, `.fpu softvfp`. Dependencies: command-line override and attribute reset logic. Integration role: tests precedence of source directives vs harness options. Risks/study: behavior depends on runner flags.

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-syntax.s`
Purpose: negative `.eabi_attribute` syntax test. Important symbols/config: bogus tag name `made_up_tag`, malformed numeric token `10asdf`, missing tag before comma, and one valid attribute. Dependencies: directive parser/diagnostics. Integration role: ensures attribute syntax errors are caught precisely. Risks/study: mixed valid/invalid lines test recovery.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-bw.s`
Purpose: automatic width selection test for `b.w`. Important symbols/config: Thumb unified `b.w .L0`. Dependencies: automatic feature/encoding selection for wide branch syntax. Integration role: verifies `.w` accepted without extra arch directives. Risks/study: tiny.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-cbz.s`
Purpose: automatic feature selection for `cbz`. Important symbols/config: Thumb unified `cbz r0,.L0`. Dependencies: auto-enable of necessary Thumb-2/v7 features. Integration role: instruction-driven architecture promotion test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-clrex.s`
Purpose: automatic feature selection for `clrex`. Important symbols/config: Thumb unified `clrex`. Dependencies: auto-enable of exclusive-access extension support. Integration role: tiny autoconfig test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-lda.s`
Purpose: automatic feature selection for `lda`. Important symbols/config: Thumb unified `lda r0,[r1]`. Dependencies: ARMv8 acquire-load autodetection. Integration role: configuration smoke test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-ldaex.s`
Purpose: automatic feature selection for `ldaex`. Important symbols/config: Thumb unified `ldaex r0,[r1]`. Dependencies: auto-enable of ARMv8 exclusive acquire instructions. Integration role: configuration smoke test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-ldaexb.s`
Purpose: automatic feature selection for `ldaexb`. Important symbols/config: Thumb unified `ldaexb r0,[r1]`. Dependencies: same as above for byte variant. Integration role: small configuration test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-ldrex.s`
Purpose: automatic feature selection for `ldrex`. Important symbols/config: Thumb unified `ldrex r0,[r0]`. Dependencies: exclusive-load autoconfig. Integration role: feature inference smoke test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-ldrexd.s`
Purpose: automatic feature selection for `ldrexd`. Important symbols/config: Thumb unified `ldrexd r0,r1,[r2]`. Dependencies: doubleword exclusive-load support inference. Integration role: configuration test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-movw.s`
Purpose: automatic feature selection for `movw`. Important symbols/config: Thumb unified `movw r0,#65535`. Dependencies: Thumb-2 immediate-move autoconfig. Integration role: configuration smoke test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-sdiv.s`
Purpose: automatic feature selection for `sdiv`. Important symbols/config: Thumb unified `sdiv r0,r0,r1`. Dependencies: IDIV autoconfig. Integration role: tiny feature inference test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/automatic-strexb.s`
Purpose: automatic feature selection for `strexb`. Important symbols/config: Thumb unified `strexb r0,r1,[r2]`. Dependencies: exclusive-store autoconfig. Integration role: tiny feature inference test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/backslash-at.s`
Purpose: macro-scrubbing and comment handling test involving `\@`. Important symbols/config: macro `bar` uses `#\@`, `#\@@comment`, raw character literals including backslash/newline and `\a`. Dependencies: macro expander, comment stripper, character-literal parser. Integration role: regression for preserving `\@` expansion counters in ARM syntax where `@` is comment-start. Risks/study: subtle lexer interaction file.

## `sources/binutils-gdb/gas/testsuite/gas/arm/barrier-bad.s`
Purpose: negative barrier operand test. Important symbols/config: invalid `isb` qualifiers/domains and bad immediates, plus invalid `dsb xyz/#34`. Dependencies: barrier operand validator. Integration role: rejects unsupported domain keywords and immediates. Risks/study: concise negative companion to `barrier.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/barrier.s`
Purpose: positive barrier operand coverage. Important symbols/config: all accepted `dmb/dsb/isb` domain keywords in lower/upper case and allowed immediates. Dependencies: barrier qualifier parser and immediate encoding checks. Integration role: comprehensive acceptance corpus for barrier syntax. Risks/study: useful reference for valid spellings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16-bad.s`
Purpose: extensive negative BFloat16 instruction test. Important symbols/config: bad type specifiers, illegal conditions, out-of-range d/q regs, wrong argument classes, bad lane indices, non-Neon conversion misuse, and Thumb IT-block unpredictability. Dependencies: BFloat16 scalar/Neon parser, type-checker, condition restrictions, lane validator. Integration role: strong regression suite for newly added BF16 support. Risks/study: comments map each failure class clearly.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16-directive.s`
Purpose: `.bfloat16` data-directive encoding coverage. Important symbols/config: normal numbers, signed zeros, NaN/Inf, extremes/subnormals, and comma lists. Dependencies: BF16 literal parser and rounding/encoding logic. Integration role: data-side complement to BF16 instruction tests. Risks/study: great reference for accepted literal spellings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16-neon.s`
Purpose: positive BF16 Neon instruction coverage. Important symbols/config: `vdot.bf16`, lane forms, `vmmla.bf16`, `vfmat/vfmab.bf16`, `vcvt.bf16.f32`, and conditional Thumb-only `vcvtne` under `COMPILING_FOR_THUMB`. Dependencies: BF16 Neon encoders and conditional restrictions by state. Integration role: main acceptance corpus for BF16 vector ops. Risks/study: comments explain why specific register numbers were chosen for encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16-non-neon.s`
Purpose: positive non-Neon BF16 conversion coverage. Important symbols/config: `vcvtb/vcvtt .bf16.f32` with Thumb IT-conditioned variants. Dependencies: scalar BF16 conversion encoders and IT interaction. Integration role: covers scalar BF16 subset separately from Neon. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16.s`
Purpose: umbrella include file for BF16 tests. Important symbols/config: `.include "bfloat16-neon.s"` and `.include "bfloat16-non-neon.s"`. Dependencies: include processing and relative file resolution. Integration role: assembles combined BF16 coverage under one manifest entry. Risks/study: no direct instructions here; value is composition.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bignum1.s`
Purpose: 64-bit integer literal emission test. Important symbols/config: `.8byte` of signed min and a large positive constant. Dependencies: big-number parser and 64-bit data emission. Integration role: data literal regression for assembler integer handling. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bl-local-2.s`
Purpose: local interworking call relocation test across ARM/Thumb sections. Important symbols/config: ARM `myfunction`, Thumb `caller`, Thumb `mythumbfunction`, ARM `armcaller`, multiple `bl` sites. Dependencies: interworking relocation selection and `.thumb_func` metadata. Integration role: validates local calls across state boundaries. Risks/study: function type annotations drive relocation behavior.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bl-local-v4t.s`
Purpose: ARMv4T local branch/call relocation coverage. Important symbols/config: Thumb code calling local Thumb/ARM and undefined symbols with `bl/beq/b`, then ARM `foo2`. Dependencies: old interworking relocation rules and local/nonlocal branch handling. Integration role: regression for v4T mixed-state control flow. Risks/study: `fooundefarm/fooundefthumb` ensure undefined-symbol relocation paths.

## `sources/binutils-gdb/gas/testsuite/gas/arm/blank.s`
Purpose: empty-file baseline for ARM. Important symbols/config: comment only. Dependencies: none beyond harness. Integration role: sanity/no-output case. Risks/study: none.

## `sources/binutils-gdb/gas/testsuite/gas/arm/blx-bad.s`
Purpose: negative BLX/local-state-switch encoding test. Important symbols/config: ARM label `ARM`, Thumb `THUMB`, multiple `blx ARM`, and raw `.inst` patterns. Dependencies: BLX relocation/encoding validation and disassembler handling of bad encodings. Integration role: checks assembler rejects or properly treats invalid state-switch forms. Risks/study: raw instructions likely probe decoder edge cases.

## `sources/binutils-gdb/gas/testsuite/gas/arm/blx-bl-convert.s`
Purpose: call-conversion test between `blx` and `bl` when target state known. Important symbols/config: Thumb `entry` does `blx label` to Thumb symbol; ARM `label2` does `blx label3` to ARM symbol. Dependencies: relocation selection and assembler optimization/conversion based on symbol state. Integration role: ensures unnecessary state-switch calls can be canonicalized. Risks/study: function annotations are essential.

## `sources/binutils-gdb/gas/testsuite/gas/arm/blx-local-thumb.s`
Purpose: Thumb-side local interworking branch/call test. Important symbols/config: `blx`/`bl` to local Thumb/ARM and undefined symbols, with local branches inside Thumb function. Dependencies: Thumb interworking relocation selection and no-reloc local short branches. Integration role: detailed local-vs-external state-switch regression. Risks/study: comments note which branches should emit no relocs.

## `sources/binutils-gdb/gas/testsuite/gas/arm/blx-local.s`
Purpose: ARM-side local interworking branch/call test. Important symbols/config: `.arch armv5t`, ARM `one` calling Thumb/ARM locals and undefineds, Thumb function `foo`, ARM `foo2` with conditional branches to Thumb symbol. Dependencies: interworking relocations, `.thumb_func`, and objdump formatting. Integration role: strong ARM-side counterpart to previous file. Risks/study: file header requests detailed objdump output, showing binary inspection is intended.

## `sources/binutils-gdb/gas/testsuite/gas/arm/branch-reloc.s`
Purpose: comprehensive nonlocal branch relocation test with mode switching. Important symbols/config: global ARM/Thumb symbols across `.text` and `.section foo,"ax"`, many `bl`/`blx` combinations. Dependencies: relocation kind selection for ARM↔Thumb and local/global symbols. Integration role: high-value linker/ABI regression for call relocations and addends. Risks/study: section split avoids objdump symbol-address ambiguity, per comment.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bundle-lock.s`
Purpose: bundle-lock behavior across ARM/Thumb and offset positions. Important symbols/config: `.bundle_align_mode 4`, macros generate `.bundle_lock`/`.bundle_unlock` around sequences of varying sizes and offsets. Dependencies: instruction bundling, alignment, and relaxation interaction. Integration role: validates bundle constraints regardless of starting offset. Risks/study: macro structure is the core; this is tooling/packing relevant, not ISA semantics.

## `sources/binutils-gdb/gas/testsuite/gas/arm/bundle.s`
Purpose: bundle-alignment behavior without explicit lock, including relaxed branches. Important symbols/config: `.bundle_align_mode 4`, macros emit ARM/Thumb instructions and branch variants at many offsets, with a far target. Dependencies: bundling, padding, and Thumb branch relaxation. Integration role: ensures emitted instructions respect bundle boundaries after relaxation. Risks/study: far-target padding intentionally forces long-branch decisions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ccs-symver.s`
Purpose: `.symver` directive syntax coverage in ARM tests. Important symbols/config: object symbol `foo` and `.symver foo,foo@version1;remove`. Dependencies: ELF symbol versioning directive parser. Integration role: assembler front-end regression unrelated to ARM ISA. Risks/study: semicolon modifier `remove` is the interesting syntax edge.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ccs.s`
Purpose: TI/CCS-style ARM syntax compatibility test. Important symbols/config: `.ref`, `.def`, `.asmfunc/.endasmfunc`, labels without colons, semicolon comments, and ARM instructions. Dependencies: alternate syntax/parser mode for TI-flavored assembly accepted by GAS. Integration role: broad syntax-compatibility regression. Risks/study: formatting/comment conventions are the real content.

## `sources/binutils-gdb/gas/testsuite/gas/arm/cde-mve-or-neon.s`
Purpose: CDE vector/coproc instruction coverage for S/D register forms shared with MVE/Neon contexts. Important symbols/config: `vcx1/2/3` and accumulator variants on `p0..p7`, `s/d` regs, many immediate ranges. Dependencies: CDE extension parser, coprocessor numbering, and scalar/vector register forms. Integration role: acceptance corpus for shared-format CDE ops. Risks/study: immediate values chosen to light up distinct bitfields.

## `sources/binutils-gdb/gas/testsuite/gas/arm/cde-mve.s`
Purpose: CDE vector/coproc instruction coverage for Q-register/MVE forms plus predicated `vptt`. Important symbols/config: `vcx1/2/3`, accumulator and `t` forms, `p0/p7`, q-regs, immediate boundaries. Dependencies: CDE+MVE parser and predicate-context handling. Integration role: validates vector-form encodings distinct from scalar forms. Risks/study: `vptt` context is part of legality surface.

## `sources/binutils-gdb/gas/testsuite/gas/arm/cde-scalar.s`
Purpose: exhaustive scalar CDE instruction coverage. Important symbols/config: `cx1/cx1d/cx2/cx2d/cx3/cx3d` and accumulator variants, use of `APSR_nzcv`, many immediate patterns, IT-block accumulator cases. Dependencies: CDE scalar parser, special APSR operand handling, coprocessor numbering. Integration role: main acceptance corpus for scalar CDE syntax. Risks/study: comments document encoding-field intent; they are the study notes.

## `sources/binutils-gdb/gas/testsuite/gas/arm/cde-warnings.s`
Purpose: negative/warning-heavy CDE test. Important symbols/config: many invalid immediates, bad coprocessor nums, out-of-range regs, `r13/r15` misuse, IT-block constrained-unpredictable cases across scalar and vector `cx*/vcx*` families. Dependencies: CDE validator and warning policy. Integration role: strong robustness suite for newly added CDE support. Risks/study: comments classify each failure/warning class.

## `sources/binutils-gdb/gas/testsuite/gas/arm/cde.s`
Purpose: umbrella CDE include file. Important symbols/config: includes scalar, MVE, and shared-form test files with explanatory comments on encoding layouts. Dependencies: `.include` handling and all CDE subfeatures. Integration role: combined assembly driver for CDE coverage. Risks/study: comments here summarize encoding formats across included files.

## `sources/binutils-gdb/gas/testsuite/gas/arm/cfi-pacbti-m.s`
Purpose: DWARF CFI coverage for PACBTI-M authenticated return state. Important symbols/config: `.arch_extension pacbti`, PAC/BTI-related `.eabi_attribute`s, `.cfi_register ra_auth_code, ip`, push/pop with `.cfi_offset/.cfi_restore`. Dependencies: CFI directive handling plus PAC-specific register numbering. Integration role: ABI/debugging-tooling regression, not opcode validation alone. Risks/study: line `ra_auth_code` mapping is the key novelty.

## `sources/binutils-gdb/gas/testsuite/gas/arm/copro-arm_v2plus-thumb_v6t2plus.s`
Purpose: coprocessor instruction syntax coverage for ARMv2+/Thumb v6T2+. Important symbols/config: `cdp/ldc/stc/mrc/mcr` with varied forms, unindexed mode `{n}`, and `APSR_nzcv` destination alias. Dependencies: coprocessor opcode parser and UAL compatibility. Integration role: broad acceptance corpus for cp10/14-style syntax. Risks/study: comments highlight unindexed addressing and APSR alias path.

## `sources/binutils-gdb/gas/testsuite/gas/arm/copro-arm_v5plus-thumb_v6t2plus.s`
Purpose: ARMv5+ coprocessor-2 instruction coverage. Important symbols/config: `cdp2/ldc2/stc2/mrc2/mcr2` including unindexed forms. Dependencies: coprocessor-2 opcode table and addressing parser. Integration role: complements first coprocessor file for “2” variants. Risks/study: small but complete family coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/copro-arm_v5teplus-thumb_v6t2plus.s`
Purpose: ARMv5TE+ `mrrc/mcrr` coverage. Important symbols/config: multiple coprocessor numbers and CR values. Dependencies: doubleword coprocessor transfer syntax. Integration role: acceptance regression for pair-register cp transfers. Risks/study: tiny.

## `sources/binutils-gdb/gas/testsuite/gas/arm/copro-arm_v6plus-thumb_v6t2plus.s`
Purpose: ARMv6+ `mrrc2/mcrr2` coverage. Important symbols/config: same idea as previous with coprocessor-2 versions. Dependencies: cp2 pair-transfer syntax. Integration role: feature-extension complement. Risks/study: tiny.

## `sources/binutils-gdb/gas/testsuite/gas/arm/crc-ext.s`
Purpose: CRC extension enablement via multiple configuration paths. Important symbols/config: `.arch armv8-a`, `.arch_extension crc`, `.fpu crypto-neon-fp-armv8`, `.arch armv8.1-a`, and several `.cpu` directives, all assembling `crc32w`. Dependencies: feature propagation from arch, fpu bundle, and cpu tables. Integration role: confirms CRC availability through all advertised mechanisms. Risks/study: configuration logic is the point.

## `sources/binutils-gdb/gas/testsuite/gas/arm/crc32-armv8-ar-bad.s`
Purpose: negative CRC32 operand test. Important symbols/config: ARM/Thumb `crc32*` and `crc32c*` using `r15`. Dependencies: CRC32 register constraint validator. Integration role: ensures `pc` is rejected in all operand positions. Risks/study: symmetric ARM/Thumb coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/crc32-armv8-ar.s`
Purpose: positive CRC32 coverage in ARM and Thumb, including `sp`. Important symbols/config: all width variants and some uses with `sp/r11/r12/r10`. Dependencies: CRC32 opcode support and accepted register-class rules. Integration role: shows `sp` is legal while `pc` is not. Risks/study: compare directly with bad file.

## `sources/binutils-gdb/gas/testsuite/gas/arm/csdb.s`
Purpose: speculative-execution barrier mnemonic coverage. Important symbols/config: `csdb`, `ssbb`, `pssbb` in Thumb and ARM. Dependencies: ARMv8 barrier/system op parser. Integration role: small acceptance test for mitigation instructions. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/depr-swp.s`
Purpose: deprecated `swp` handling across architectures. Important symbols/config: `.arch armv4`, `.arch armv6`, `.arch armv7-a`, all using `swp`. Dependencies: deprecation warning/acceptance policy by architecture. Integration role: ensures `swp` remains parseable where intended despite deprecation. Risks/study: outcome likely warning-based in harness.

## `sources/binutils-gdb/gas/testsuite/gas/arm/dest-unpredictable.s`
Purpose: warnings for destination-register aliasing in `mrrc/mrrc2`. Important symbols/config: duplicate destinations `r1,r1` vs valid mixed-register pairs, in ARM and Thumb. Dependencies: unpredictability warning logic. Integration role: distinguishes warning-worthy vs okay operand aliasing. Risks/study: comments summarize intended warning behavior.

## `sources/binutils-gdb/gas/testsuite/gas/arm/dfb.s`
Purpose: ARMv8-R `dfb` instruction coverage. Important symbols/config: `.arch armv8-r`, ARM and Thumb forms, conditional `dfbne/dfbeq` under IT. Dependencies: new instruction availability and conditional Thumb handling. Integration role: acceptance corpus for a niche v8-R op. Risks/study: IT-conditioned forms are notable.

## `sources/binutils-gdb/gas/testsuite/gas/arm/directives.s`
Purpose: same-line ARM-specific directive parsing test. Important symbols/config: `.cpu`, `.arch`, `.arch_extension`, `.syntax`, `.thumb`, `.code`, `.req/.unreq`, and `.eabi_attribute` separated by semicolons. Dependencies: directive parser, statement separator handling, register aliases. Integration role: ensures multiple directives and instructions can coexist on one line. Risks/study: syntax robustness is the whole point.

## `sources/binutils-gdb/gas/testsuite/gas/arm/dis-data.s`
Purpose: data-only disassembly test. Important symbols/config: three `.word` values under unified syntax. Dependencies: objdump mapping/data disassembly behavior. Integration role: baseline for distinguishing code vs data rendering. Risks/study: no symbols or functions, so mapping symbols matter externally.

## `sources/binutils-gdb/gas/testsuite/gas/arm/dis-data2.s`
Purpose: function-marked data disassembly test. Important symbols/config: `main` marked `%function` but contains only words. Dependencies: disassembler’s treatment of function symbols over raw data. Integration role: checks whether symbol type biases decoding. Risks/study: compare with `dis-data.s` and `dis-data3.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/dis-data3.s`
Purpose: mixed data-plus-code disassembly test. Important symbols/config: function `main` starts with words then `nop`. Dependencies: mapping symbol generation and disassembler resynchronization. Integration role: tests transition from data to code inside a function symbol. Risks/study: useful objdump edge case.

## `sources/binutils-gdb/gas/testsuite/gas/arm/dotprod-illegal.s`
Purpose: negative dot-product instruction validation. Important symbols/config: wrong suffixes (`.s8/.u16/.u32`), bad scalar base regs, bad lane indices for `vudot/vsdot`. Dependencies: dot-product extension parser/type checker. Integration role: rejects malformed dot-product forms. Risks/study: tightly scoped.

## `sources/binutils-gdb/gas/testsuite/gas/arm/dotprod.s`
Purpose: positive dot-product coverage. Important symbols/config: macros generate `vudot.u8` and `vsdot.s8` on d/q regs and scalar-lane variants. Dependencies: dot-product extension encoders. Integration role: acceptance corpus for ARMv8.4-style dot-product ops. Risks/study: macros provide broad register/lane coverage efficiently.

## `sources/binutils-gdb/gas/testsuite/gas/arm/eabi_attr_1.s`
Purpose: mixed numeric/string EABI attribute syntax test. Important symbols/config: `.cpu arm1136jf-s`, attributes `32,3,"GNU"`, `28,1`, `128,1234`, `129,"bar"`. Dependencies: attribute directive parser for variable arity/type. Integration role: regression for numeric and vendor-specific attribute payloads. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ehabi-pacbti-m.s`
Purpose: EHABI and CFI interaction with PACBTI-M. Important symbols/config: `.fnstart/.fnend`, `.pacspval`, `pac/aut`, `.save`, `.cfi_*` directives and `ra_auth_code` register 143. Dependencies: EHABI unwind directives, DWARF CFI, PAC-aware return-address auth metadata. Integration role: debug/unwind tooling regression rather than pure ISA test. Risks/study: stack state and restore directives are the real payload.

## `sources/binutils-gdb/gas/testsuite/gas/arm/el_segundo.s`
Purpose: ARMv5E DSP instruction coverage. Important symbols/config: `smla*`, `smul*`, `qadd/qdadd/qsub/qdsub` with some conditions. Dependencies: v5E multiply-accumulate and saturating arithmetic opcode tables. Integration role: positive historical ISA corpus. Risks/study: comment says “generate right code for v5e instructions”; broad acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/arm/float16-bad.s`
Purpose: negative/edge `.float16` directive test. Important symbols/config: huge out-of-range values, `.float16_format alternative`, NaN/Inf spellings. Dependencies: half-precision literal parser, overflow handling, alternate-format rules. Integration role: ensures assembler diagnoses unsupported/overflow encodings. Risks/study: distinguishes IEEE vs alternative format semantics.

## `sources/binutils-gdb/gas/testsuite/gas/arm/float16-eabi.s`
Purpose: tiny `.float16` emission test in EABI context. Important symbols/config: `10.1` and `0.5`. Dependencies: half-precision data emission. Integration role: simple positive baseline possibly used for object-attribute checks. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/float16-format-bad.s`
Purpose: negative `.float16_format` directive syntax test. Important symbols/config: valid `ieee/alternative` then invalid `monkeys`, `...`, and missing operand. Dependencies: directive parser and diagnostic quality. Integration role: rejects unknown format names and malformed uses. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/float16.s`
Purpose: positive `.float16` directive coverage across IEEE and alternative formats. Important symbols/config: normals, subnormals, zeros, NaN/Inf, extreme values, comma lists, and `.float16_format alternative`. Dependencies: half-precision parser/encoder and format switching. Integration role: data-emission acceptance corpus. Risks/study: useful literal reference file.

## `sources/binutils-gdb/gas/testsuite/gas/arm/fp-directive.s`
Purpose: generic floating-data directive coverage. Important symbols/config: `.float`, `.double`, `.single`, `.dc.s`, `.dc.d`, `.float16`. Dependencies: data directive parser and floating literal handling. Integration role: ensures all floating pseudo-ops emit correctly together. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/fpu-rst.s`
Purpose: architecture/FPU state reset semantics test. Important symbols/config: `.arch armv8-a`, `.arch_extension fp`, `.fpu vfpv2/fp-armv8`, repeated `vfms.f32` comments marking OK/ERROR expectations. Dependencies: feature-reset logic when `.arch` or `.fpu` directives change. Integration role: catches stale-feature bugs in assembler state. Risks/study: comments are the expected behavior.

## `sources/binutils-gdb/gas/testsuite/gas/arm/fpv5-d16.s`
Purpose: Thumb FPv5-D16 coverage. Important symbols/config: same families as v7E-M FPv5-D16 file but without explicit arch wrapper. Dependencies: FPv5-D16 opcode support. Integration role: generic acceptance corpus. Risks/study: subset mirrors other FPv5 tests.

## `sources/binutils-gdb/gas/testsuite/gas/arm/fpv5-sp-d16.s`
Purpose: Thumb FPv5-SP-D16 coverage. Important symbols/config: single-precision `vsel`, `vmaxnm/vminnm`, `vcvt*`, `vrint*`. Dependencies: SP-only FPv5 subset. Integration role: acceptance baseline for soft subset. Risks/study: compare with D16 variant for absent DP ops.

## `sources/binutils-gdb/gas/testsuite/gas/arm/got_prel.s`
Purpose: GOT_PREL relocation test in Thumb PIC code. Important symbols/config: `.text.foo`, function `foo`, local label `.LPIC0`, data word `i(GOT_PREL)+(.-(.LPIC0+4))`. Dependencies: GOT_PREL relocation syntax and literal-pool arithmetic. Integration role: linker-facing PIC regression. Risks/study: relocation expression inside `.word` is the key item.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-alu-encoding-bad.s`
Purpose: negative encoding-range test for ALU group relocations. Important symbols/config: macro emits `#:pc_g0/g1/g2`, `#:sb_g0/g1/g2` and `_nc` variants on `add/adds` with offsets `±0x11001`. Dependencies: ARM group relocation parsing and immediate-range encoding limits. Integration role: ensures oversized addends fail at encoding stage. Risks/study: local vs external symbol variants test both resolution paths.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-alu-parsing-bad.s`
Purpose: negative parsing test for ALU group relocations. Important symbols/config: disallowed use on `sub/subs` and nonexistent `pc_g2_nc/sb_g2_nc`. Dependencies: relocation-syntax parser. Integration role: catches illegal relocation names and instruction classes early. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-alu.s`
Purpose: positive ALU group relocation coverage. Important symbols/config: macros emit `pc_g0/g1/g2`, `_nc`, `sb_g0/g1/g2` on `add/adds` with positive and negative offsets; comment notes negative offsets switch to SUB(S). Dependencies: group relocation parser and pseudo opcode selection. Integration role: linker/ABI-related test for split-addend reloc syntax. Risks/study: comments explain automatic SUB conversion.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldc-encoding-bad.s`
Purpose: negative encoding-range test for LDC/VFP group relocations. Important symbols/config: macros apply `pc_g*`/`sb_g*` to `ldc/stc/ldc2/...`, `flds/fsts/fldd/fstd/vldr/vstr` with addends `0x1` and `0x808`. Dependencies: group reloc encoders for coprocessor/VFP loads-stores. Integration role: ensures magnitude limits are enforced. Risks/study: file is large because it covers many mnemonic families with same rule.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldc-parsing-bad.s`
Purpose: negative parsing test for LDC/VFP group relocations. Important symbols/config: nonexistent `_nc` variants and bogus `#:foo:` applied to `ldc/stc` and VFP load/store families. Dependencies: relocation parser. Integration role: rejects unsupported relocation classes before encoding. Risks/study: one line has `vldr d0 FIXME`, showing historically shaky support area.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldc.s`
Purpose: positive LDC/VFP group relocation coverage. Important symbols/config: same families as bad file with legal addend `0x214` positive/negative. Dependencies: coprocessor/VFP group relocation emission. Integration role: linker-facing acceptance corpus. Risks/study: parallels ALU/LDR group relocation files.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldr-encoding-bad.s`
Purpose: negative encoding-range test for LDR/STR/LDRB/STRB group relocations. Important symbols/config: macros use `pc_g0/g1/g2` and `sb_g0/g1/g2` with `±4096`. Dependencies: 12-bit offset limit enforcement. Integration role: ensures magnitude overflow is rejected for both external and local symbols. Risks/study: comments clearly state the architectural limit.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldr-parsing-bad.s`
Purpose: negative parsing test for LDR-style group relocations. Important symbols/config: unsupported `_nc` variants and bogus `#:foo:` on `ldr/str/ldrb/strb`. Dependencies: relocation-syntax parser. Integration role: validates rejection of nonexistent relocation names. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldr.s`
Purpose: positive LDR-style group relocation coverage. Important symbols/config: legal `±4095` addends on `ldr/str/ldrb/strb` with external and local symbols. Dependencies: group relocation emission and unresolved-local handling. Integration role: linker-facing acceptance corpus. Risks/study: comments note local symbols should remain unresolved for linker, not assembler.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldrs-encoding-bad.s`
Purpose: negative range test for LDRD/STRD/LDRH/STRH/LDRSH/LDRSB group relocations. Important symbols/config: legal reloc classes but illegal `±256` addends. Dependencies: 8-bit magnitude limit enforcement for halfword/doubleword forms. Integration role: complements LDR bad file for narrower-offset instructions. Risks/study: local and external cases both covered.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldrs-parsing-bad.s`
Purpose: negative parsing test for LDRS group relocations. Important symbols/config: unsupported `_nc` variants and bogus `#:foo:` on `ldrd/strd/ldrh/strh/ldrsh/ldrsb`. Dependencies: relocation parser. Integration role: syntactic rejection complement to range tests. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldrs.s`
Purpose: positive LDRS group relocation coverage. Important symbols/config: legal `±255` addends on halfword/doubleword/signed-byte loads with local and external symbols. Dependencies: relocation emission for narrow-offset load/store families. Integration role: acceptance corpus for these relocation classes. Risks/study: comments document the 8-bit limit.

## `sources/binutils-gdb/gas/testsuite/gas/arm/half-prec-neon.s`
Purpose: positive Neon half-precision conversion coverage. Important symbols/config: `vcvt.f16.f32 d0,q1` and reverse `vcvt.f32.f16 q5,d6`. Dependencies: half-precision Neon conversion encoders. Integration role: concise acceptance test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/half-prec-psyntax.s`
Purpose: alternative/pseudo syntax coverage for half-precision conversions. Important symbols/config: typed operands `d0.f16`, `q1.f32`, `vcvtt/vcvtb`. Dependencies: parser support for “programmer’s syntax” type annotations. Integration role: ensures typed operand spelling maps to canonical encodings. Risks/study: syntax-focused.

## `sources/binutils-gdb/gas/testsuite/gas/arm/half-prec-vfpv3.s`
Purpose: extensive VFPv3 half-precision conversion coverage with conditions. Important symbols/config: `vcvtt/vcvtb` between `f32` and `f16` under all condition codes. Dependencies: VFP half-precision opcodes and conditional ARM encoding. Integration role: positive corpus for older scalar half-conversion forms. Risks/study: exhaustive by condition suffix.

## `sources/binutils-gdb/gas/testsuite/gas/arm/hlt.s`
Purpose: `hlt` availability across architecture levels. Important symbols/config: macro `gen_for_arch` emits ARM and optional Thumb `hlt/hlt 0xf` from `armv8-a` down to `armv1`. Dependencies: pseudo or architectural backport policy for `hlt`. Integration role: verifies accepted syntax across historical arches as GAS feature. Risks/study: surprising breadth is intentional.

## `sources/binutils-gdb/gas/testsuite/gas/arm/i8mm.s`
Purpose: Int8 matrix multiply and dot-product extension coverage. Important symbols/config: `vusmmla/vummla/vsmmla`, `vusdot/vsudot` on q and d regs with lane forms, plus typed operand syntax. Dependencies: i8mm extension encoder and type parser. Integration role: acceptance corpus for integer matrix instructions. Risks/study: typed and untyped syntaxes are both exercised.

## `sources/binutils-gdb/gas/testsuite/gas/arm/immed.s`
Purpose: constant-expression folding test for immediates without relocations. Important symbols/config: arithmetic like `(. - bar - 8)` in `mov/ldr`, mask `& 0xff`, large `.space`. Dependencies: expression evaluator and immediate-range folding. Integration role: ensures assembler resolves purely local expressions directly. Risks/study: comments explicitly say no relocations should be needed.

## `sources/binutils-gdb/gas/testsuite/gas/arm/immed2.s`
Purpose: modified-immediate-with-rotate syntax test. Important symbols/config: `cmplt r1,#0x9c,4`. Dependencies: older immediate-rotate parser. Integration role: small regression for noncanonical immediate syntax. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/insn-error-a.s`
Purpose: ARM-state instruction error recovery test. Important symbols/config: `.arch armv7a`, `.arm`, invalid `movne r33,r9`. Dependencies: register-range diagnostics in ARM mode. Integration role: ensures error pinpointing without destabilizing later mode switch. Risks/study: tiny.

## `sources/binutils-gdb/gas/testsuite/gas/arm/insn-error-t.s`
Purpose: Thumb-state instruction error recovery test. Important symbols/config: `.thumb`, `movne r1,r9`. Dependencies: conditional Thumb legality checks. Integration role: mode-specific diagnostic regression. Risks/study: tiny.

## `sources/binutils-gdb/gas/testsuite/gas/arm/inst-po-2.s`
Purpose: `.inst/.inst.w/.inst.n` directive edge cases. Important symbols/config: `.inst .L1`, ARM/Thumb mode switches, wide/narrow raw encodings, `1<<31`. Dependencies: raw-instruction directive parsing of expressions and width qualifiers. Integration role: ensures `.inst*` works with labels and large constants. Risks/study: mixed ARM/Thumb widths are the main point.

## `sources/binutils-gdb/gas/testsuite/gas/arm/inst-po-3.s`
Purpose: `.inst` in Thumb with IT-pattern raw encodings and interleaved data. Important symbols/config: comments decode expected IT/mov sequence, `.word 0x1234`, `.inst 0xbf0b + 1, ...`. Dependencies: raw instruction emission, IT auto-recognition, and data/code mapping. Integration role: regression for `.inst`-produced conditional sequences. Risks/study: comments describe intended decoded instructions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/inst-po.s`
Purpose: raw instruction directive coverage in ARM and Thumb. Important symbols/config: `.inst`, `.inst.n`, `.inst.w` producing mov/IT sequences and data word. Dependencies: raw encoding directives and width enforcement. Integration role: baseline `.inst` functionality test. Risks/study: comments map machine words back to mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/arm/inst.s`
Purpose: very large baseline ARM instruction corpus. Important symbols/config: classic ARM data-processing, multiply, loads/stores, LDM/STM aliases, SWI, branches, shift syntaxes, mixed case register aliases. Dependencies: core ARM parser/encoder across broad ISA. Integration role: foundational smoke/regression file for basic ARM syntax. Risks/study: historical syntax variants make it especially useful for legacy parser behavior.

## `sources/binutils-gdb/gas/testsuite/gas/arm/itblock.s`
Purpose: helper macro file defining all-true IT blocks. Important symbols/config: macro `itblock num cond=""` emits `it/itt/ittt/itttt`. Dependencies: macro language, conditional assembly, `.it` directive. Integration role: reusable support file for other tests. Risks/study: no direct instructions besides IT emission.

## `sources/binutils-gdb/gas/testsuite/gas/arm/iwmmxt-bad.s`
Purpose: negative Intel Wireless MMX register-class test. Important symbols/config: illegal `wldrw/wstrw` with `wcgr0`, bad `tmcr wibble`, unknown register names. Dependencies: iWMMXt register namespace/type validation. Integration role: rejects wrong register banks for load/store/control ops. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/iwmmxt-bad2.s`
Purpose: negative iWMMXt offset-range/alignment tests. Important symbols/config: `wldrd/wstrd/wstrb/wstrh/wldrb/wldrh` with bad offsets. Dependencies: iWMMXt address-offset validation. Integration role: catches encoding-range errors. Risks/study: focused.

## `sources/binutils-gdb/gas/testsuite/gas/arm/iwmmxt-wldsttbh.s`
Purpose: iWMMXt byte/halfword transfer with post-index zero offset. Important symbols/config: `wldrb/wldrh/wstrb/wstrh [r1],#0`. Dependencies: iWMMXt addressing parser. Integration role: regression for a specific accepted addressing form. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/iwmmxt.s`
Purpose: broad iWMMXt instruction coverage. Important symbols/config: many `t*`, `w*` media ops, loads/stores, accumulates, pack/unpack, shifts, wcgr control regs. Dependencies: iWMMXt opcode tables, register banks, and condition suffixes. Integration role: comprehensive acceptance corpus for this legacy extension. Risks/study: huge namespace inventory; comments only note a.out padding.

## `sources/binutils-gdb/gas/testsuite/gas/arm/iwmmxt2.s`
Purpose: iWMMXt2 extension coverage. Important symbols/config: arithmetic variants, `wldrd/wstrd` with indexed addressing, `wmerge`, `wmia*`, `wqmul*`, immediate shift/rotate forms. Dependencies: iWMMXt2 opcode/parser support. Integration role: extends prior file to newer extension set. Risks/study: address-mode variety is a major edge surface.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ld-sp-warn.s`
Purpose: warnings for loading into `sp` with problematic addressing. Important symbols/config: Thumb unified `ldr sp,[...]!`, post-index, plain load, and `ldrsb sp,...`. Dependencies: constrained-unpredictable warning logic for SP destinations. Integration role: ensures assembler warns on dubious SP loads but not neighboring legal forms. Risks/study: compare legal `ldr r1,...` line.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldconst.s`
Purpose: `ldr reg, =expr` literal-pool pseudo coverage. Important symbols/config: constants across modified-immediate/literal-pool boundaries, conditionals, macros loading `=ext_symbol` and `=ext_symbol + 0x1000`, explicit `.pool`. Dependencies: literal-pool manager and constant-materialization heuristics. Integration role: high-value pseudo-op regression. Risks/study: macro at end exercises symbol literals in several regs.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldgesb-bad.s`
Purpose: negative Thumb IT/conditional alias test for `ldgesb`. Important symbols/config: `it ge` then `ldgesb`. Dependencies: legality of GE-conditional signed-byte load mnemonic in Thumb. Integration role: rejects unsupported conditional spelling. Risks/study: concise counterpart to valid `ldsgeb.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldgesh-bad.s`
Purpose: negative Thumb IT/conditional alias test for `ldgesh`. Important symbols/config: `it ge` then `ldgesh`. Dependencies: same as above for halfword form. Integration role: ensures bad alias rejected. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldr-bad.s`
Purpose: negative ARM-state load/store constraint test. Important symbols/config: writeback hazards, illegal `pc` literal offsets, bad register-index use, and store hazards. Dependencies: ARM load/store semantic validator. Integration role: catches constrained-unpredictable or undefined ARM forms. Risks/study: comments explain each invalid class.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldr-global.s`
Purpose: PC-relative loads from global objects in same text segment. Important symbols/config: `.arch armv7-a`, `.fpu vfp`, ARM `ldr/ldrsh/vldr`, Thumb `ldr/ldr.n/vldr/ldr.w`, global `bar`. Dependencies: relocation forcing logic for global symbols in same section. Integration role: regression for `arm_force_relocation` behavior. Risks/study: comment points directly to implementation hook.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldr-t-bad.s`
Purpose: negative Thumb load/store constraint test. Important symbols/config: writeback hazards, IT-block restrictions with `r15`, bad register-index use, and `ldrt r0,=0x0` regression line. Dependencies: Thumb load/store semantic validator and pseudo-op restrictions. Integration role: Thumb counterpart to `ldr-bad.s`. Risks/study: comments are the main study guide.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldr-t.s`
Purpose: positive Thumb load/store constraint coverage. Important symbols/config: valid combinations for immediate, literal, register, IT-block, writeback, and `r15` where allowed. Dependencies: Thumb load/store encoders and legality checks. Integration role: acceptance counterpart to `ldr-t-bad.s`. Risks/study: comments explicitly distinguish valid edge cases.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldr.s`
Purpose: positive ARM-state load/store constraint coverage. Important symbols/config: valid/conditionally valid immediate, literal, register, and writeback forms for `ldr/str`. Dependencies: ARM-state addressing validator. Integration role: acceptance counterpart to `ldr-bad.s`. Risks/study: comments spell out the legality conditions being exercised.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldrd-unpredictable.s`
Purpose: warnings for unpredictable `ldrd/strd` register overlap. Important symbols/config: overlapping base/index/destination register combinations. Dependencies: ARM semantic warning logic for doubleword transfers. Integration role: ensures assembler recognizes unpredictable overlaps. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldsgeb.s`
Purpose: positive Thumb conditional alias acceptance for `ldsgeb`. Important symbols/config: `it ge` then `ldsgeb r1,[r11,#4]`. Dependencies: Thumb conditional alias/parser. Integration role: valid counterpart to `ldgesb-bad.s`. Risks/study: tiny.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldsgeh.s`
Purpose: positive Thumb conditional alias acceptance for `ldsgeh`. Important symbols/config: `it ge` then `ldsgeh`. Dependencies: same for halfword form. Integration role: valid counterpart to `ldgesh-bad.s`. Risks/study: tiny.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldst-offset0.s`
Purpose: zero-offset normalization test for load/store syntax. Important symbols/config: many `#-0`, `#1-1`, omitted offsets, writeback/post-index forms, `ldrbt/strbt`, `ldc/stc`, and repeated literal loads. Dependencies: expression folding and canonicalization of zero offsets. Integration role: ensures assembler treats algebraic zero consistently across families. Risks/study: rich parser-edge file.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldst-pc.s`
Purpose: load/store with `pc` as base register. Important symbols/config: `ldr/ldrb/ldrd/ldrh/ldrsb/ldrsh`, `pld/pli`, and corresponding stores using `pc`. Dependencies: operand legality and encoding for `pc`-relative register-indexed forms. Integration role: acceptance/diagnostic boundary test for PC as base. Risks/study: unusual because some forms are architecturally dubious but still parse/encode.

## `sources/binutils-gdb/gas/testsuite/gas/arm/load-pseudo.s`
Purpose: basic `ldr =expr` pseudo test. Important symbols/config: constants `0x30` and `0x70000000`. Dependencies: literal-pool vs immediate materialization heuristics. Integration role: minimal smoke test for load-pseudo handling. Risks/study: smaller cousin of `ldconst.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/local_function.s`
Purpose: local function symbol typing across sections. Important symbols/config: `foo` in `.text` branches to `bar` in `.text.bar`, both `%function`. Dependencies: symbol typing, section transitions, and local branch relocation. Integration role: ensures local function metadata survives cross-section layout. Risks/study: simple ELF metadata case.

## `sources/binutils-gdb/gas/testsuite/gas/arm/local_label_coff.s`
Purpose: COFF local-label handling. Important symbols/config: label `Lused_label` referenced by `.word`. Dependencies: object-format-specific local symbol retention rules. Integration role: verifies COFF local labels remain usable in expressions. Risks/study: format-specific.

## `sources/binutils-gdb/gas/testsuite/gas/arm/local_label_elf.s`
Purpose: ELF local-label handling. Important symbols/config: `.Lused_label` referenced by `.word`. Dependencies: ELF local symbol naming conventions. Integration role: ensures local labels are kept/resolved correctly in ELF objects. Risks/study: format-specific twin of previous.

## `sources/binutils-gdb/gas/testsuite/gas/arm/local_label_wince.s`
Purpose: WinCE local-label handling. Important symbols/config: `.Lused_label` referenced by `.word`. Dependencies: PE/WinCE local symbol conventions. Integration role: object-format-specific regression. Risks/study: format-specific.

## `sources/binutils-gdb/gas/testsuite/gas/arm/macro-pld.s`
Purpose: macro vararg/token-pasting robustness with `pld`. Important symbols/config: macro `foo arg, rest:vararg` emits `\rest`, invoked with `pld [r0]` and `push {r0}`. Dependencies: macro scrubbing and bracket/comment handling. Integration role: ensures `pld` syntax survives macro expansion. Risks/study: parser hygiene more than ISA.

## `sources/binutils-gdb/gas/testsuite/gas/arm/macro-vld1.s`
Purpose: macro expansion with embedded backslash register in Neon load. Important symbols/config: nested macros and `vld1.8 {d0},[\B]`. Dependencies: macro parameter substitution inside bracketed Neon syntax. Integration role: regression for macro expansion over vector-load operands. Risks/study: whitespace variation is deliberate.

## `sources/binutils-gdb/gas/testsuite/gas/arm/macro1.s`
Purpose: macro scrub test for register-list expansion. Important symbols/config: macro `popret regs` expands to `ldmia sp!, {\regs, pc}` and called with string `"r4, r5"`. Dependencies: macro string handling and register-list parsing. Integration role: ensures quoted register-list fragments expand cleanly. Risks/study: very targeted.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapdir.s`
Purpose: mapping-symbol generation test around `.arm/.thumb` and section changes. Important symbols/config: `.fini_array`, `.code` section, `.bss`, `.tcode`, mode switches without instructions in some places. Dependencies: ARM mapping-symbol emission logic. Integration role: ensures mode directives alone do not create duplicate or misplaced mapping symbols. Risks/study: comments state exact mapping expectations.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapmisc.s`
Purpose: mapping-symbol classification across many data directives in a function section. Important symbols/config: strings, floats, fills, incbin, `ldr r0,=string`, trailing `.align`. Dependencies: mapping-symbol emission and literal pool placement. Integration role: stress test for code/data boundary marking. Risks/study: comment at end highlights trailing-align/literal-pool edge case.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapping.s`
Purpose: basic mapping-symbol generation across ARM, Thumb, `.data`, and custom executable section. Important symbols/config: ARM function `mapping`, Thumb function `thumb_mapping`, data word, section `foo`. Dependencies: ARM mapping-symbol insertion by section/state. Integration role: baseline mapping-symbol regression. Risks/study: mode annotations and section transitions are the payload.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapping2.s`
Purpose: mapping-symbol behavior with metadata directives and `.ident ""`. Important symbols/config: Thumb `main`, push/pop/bx, trailing `nop`. Dependencies: mapping-symbol generation with function metadata and empty ident string. Integration role: catches subtle section-end mapping issues. Risks/study: mostly ELF metadata interplay.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapping3.s`
Purpose: mapping-symbol behavior for leading data in `.text` followed by code. Important symbols/config: `.word 0`, `nop`. Dependencies: code/data mapping in executable sections. Integration role: simple boundary test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapping4.s`
Purpose: mapping-symbol behavior across repeated `.text/.data/.text` switches. Important symbols/config: `nop`, `.word 0`, `nop`. Dependencies: section-local mapping-symbol restart logic. Integration role: ensures correct symbols after returning to `.text`. Risks/study: tiny.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapsecs.s`
Purpose: mapping-symbol correctness in multiple `.text.*` sections with code/data interleaving. Important symbols/config: functions `f1`/`f2`, inner labels, `.word 1` inside text. Dependencies: section-scoped mapping-symbol emission. Integration role: tests mapping boundaries in split text sections. Risks/study: data in function section is deliberate.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapshort.s`
Purpose: mapping-symbol behavior with short data items inside mixed ARM/Thumb code. Important symbols/config: `.code 32/16`, `nop`, `.long/.short/.byte`, branch, labels `foo/bar`, data section `wibble`. Dependencies: code/data mapping granularity in mixed-width instruction streams. Integration role: stress test for dense alternation of code and data. Risks/study: short data between Thumb instructions is the main edge.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mask_1-armv8-ar.s`
Purpose: disassembler mask/unpredictable decoding regression. Important symbols/config: raw `.inst` values annotated with expected `mcr2` or `<UNDEFINED>` disassembly. Dependencies: ARMv8-A/R disassembler decode tables and unpredictable formatting. Integration role: objdump-side regression more than assembler parsing. Risks/study: comments are the expected outputs.

## `sources/binutils-gdb/gas/testsuite/gas/arm/missing.s`
Purpose: missing-operand diagnostic test for branch mnemonics. Important symbols/config: bare `bl` and `blx`. Dependencies: parser arity checking. Integration role: simple error-path coverage. Risks/study: tiny.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mov-highregs-any.s`
Purpose: generic acceptance of Thumb high-register `mov`. Important symbols/config: `.thumb`, `mov r8,r8`. Dependencies: instruction-driven arch inference and high-reg syntax. Integration role: tiny autoconfig/acceptance test. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mov-lowregs-any.s`
Purpose: generic acceptance of Thumb low-register `mov`. Important symbols/config: `.thumb`, `mov r0,r0`. Dependencies: baseline Thumb move parsing. Integration role: contrast case to high-reg file. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/movs-thumb1-reloc-local-armv7-m.s`
Purpose: Thumb-1 split-relocation test for `movs` on v7-M. Important symbols/config: `#:upper*/#:lower*` against local `bar`, large gap via `.space`. Dependencies: movs-specific relocation parser. Integration role: complements `adds` variant. Risks/study: local symbol and distance matter.

## `sources/binutils-gdb/gas/testsuite/gas/arm/movs-thumb1-reloc-local.s`
Purpose: same `movs` split-relocation test on v6S-M. Important symbols/config: identical structure. Dependencies: architecture support parity. Integration role: low-end Thumb coverage. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/movw-local.s`
Purpose: local symbol `movw/movt` relocation test in ARM and Thumb. Important symbols/config: `#:lower16: bar`, `#:upper16: bar`, large `.space`. Dependencies: MOVW/MOVT relocation emission across states. Integration role: ABI/tooling-relevant immediate-split relocation regression. Risks/study: straightforward.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-arm-v6.s`
Purpose: ARMv6 ARM-state PSR namespace coverage. Important symbols/config: `mrs` from `apsr/cpsr/spsr`, `msr` to `apsr_nzcvq`, `cpsr_f`, `spsr` with immediate and register forms. Dependencies: ARMv6 PSR naming rules. Integration role: acceptance corpus for v6-specific register names. Risks/study: distinguishes APSR vs CPSR availability.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-arm-v7-a-bad.s`
Purpose: negative ARMv7-A PSR namespace test. Important symbols/config: illegal `mrs apsr_nzcvq`, `mrs iapsr`, `msr iapsr`, `msr apsr`. Dependencies: A-profile special-register naming restrictions. Integration role: rejects M-profile-only names/forms in ARM-state A-profile. Risks/study: compact.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-arm-v7-a.s`
Purpose: positive ARMv7-A PSR namespace coverage. Important symbols/config: `mrs apsr/cpsr/spsr`, `msr apsr_nzcvqg`, etc. Dependencies: A-profile PSR parsing. Integration role: acceptance counterpart to previous. Risks/study: note `apsr_nzcvqg` accepted on A-profile.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-thumb-v6t2.s`
Purpose: Thumb v6T2 PSR register coverage. Important symbols/config: `mrs apsr/cpsr/spsr`, `msr` back to them. Dependencies: v6T2 Thumb support for these names. Integration role: mode/profile-specific acceptance test. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-thumb-v7-m-bad.s`
Purpose: negative Thumb v7-M system-register naming test. Important symbols/config: illegal `mrs cpsr/spsr`, bad `msr` field names like `xpsr_nncvq`, and forbidden `cpsr_f`. Dependencies: M-profile register-name validator. Integration role: rejects A-profile names on M-profile. Risks/study: tight negative corpus.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-thumb-v7-m.s`
Purpose: positive Thumb v7-M `mrs/msr` coverage. Important symbols/config: `apsr/eapsr/primask`, `xpsr_nzcvq`, `iapsr_nzcvq`. Dependencies: M-profile system-register namespace. Integration role: acceptance baseline. Risks/study: concise.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-thumb-v7e-m.s`
Purpose: positive Thumb v7E-M system-register coverage. Important symbols/config: `apsr`, `eapsr`, `primask`, `apsr_nzcvqg`, `iapsr_g`, `basepri_max`. Dependencies: v7E-M extra register fields. Integration role: acceptance test for E-M profile extensions. Risks/study: minimal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/msr-imm.s`
Purpose: exhaustive immediate-form `msr` syntax coverage. Important symbols/config: many permutations of `APSR_*`, `CPSR_*`, and `SPSR_*` field combinations with same immediate. Dependencies: parser normalization of field-set order and duplicates. Integration role: strong syntax regression for status-register immediate writes. Risks/study: the massive combinatorial list is the point; all field-order permutations should parse equivalently.
