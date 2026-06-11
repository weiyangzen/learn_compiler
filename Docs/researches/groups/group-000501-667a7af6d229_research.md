## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-global.s`
Purpose: GCC-emitted LoongArch test for accessing external `g_nopic` without local definition. Important symbols/config: `main`, `%got_pc_hi20/%got_pc_lo12`, PLT calls to `printf`/`abort`, and full DWARF/CFI payload from `-g -O0`. Integration/risk/study: validates GOT-based nonlocal data access and debug-section preservation; the key path is compare against `0x12345678`, not the bulky DWARF tables.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-local.s`
Purpose: Same value-check program, but `g_nopic` is defined locally in `.data`. Important symbols/config: local object `g_nopic`, `main`, `%pc_hi20/%pc_lo12` direct PC-relative addressing instead of GOT. Integration/risk/study: contrasts linker behavior for local non-PIC data references; the DWARF entry also records a concrete location for `g_nopic`.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-weak-global.s`
Purpose: Variant of the nonlocal test where `g_nopic` is declared weak and undefined in this file. Important symbols/config: `main`, `.weak g_nopic`, GOT-based loads, PLT `printf`/`abort`. Integration/risk/study: exercises weak-undefined data resolution under the same access sequence as `nopic-global.s`; watch how weak binding changes relocation treatment without changing code shape much.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-weak-local.s`
Purpose: Local-definition counterpart for a weak data symbol. Important symbols/config: `.weak g_nopic`, local `.data` object, `%pc_hi20/%pc_lo12` addressing, debug info with a concrete symbol location. Integration/risk/study: checks that weakness does not force GOT indirection when the definition is local and non-preemptible.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/old-tls-le.s`
Purpose: Regression test for the original TLS local-exec sequence after linker relax support was added. Important symbols/config: `.tbss` symbol `aa`, `%le_hi20/%le_lo12`, thread pointer register `$r2`. Integration/risk/study: ensures old LE code still links and stores through TP-relative address formation; there is no prologue/epilogue because only relocation semantics matter.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/partial-link-align-a.s`
Purpose: Minimal producer of a `la.local` relocation against section symbol `.text`. Important symbols/config: single `la.local $t0, .text`. Integration/risk/study: meant for partial-link alignment behavior when combined with another object; the section symbol reference is the interesting part.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/partial-link-align-b.s`
Purpose: Companion object that contributes alignment pressure. Important symbols/config: `.align 4`, `ret`. Integration/risk/study: used with `partial-link-align-a.s` to see whether partial linking preserves or adjusts section alignment correctly.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/pcala64.s`
Purpose: Tiny PC-relative address materialization test. Important symbols/config: `_start`, `la.pcrel $a0, $t0, sym`, local `.data` symbol `sym`. Integration/risk/study: focuses on 64-bit PCALA relocation/macro expansion and correct symbol reachability.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/pie_discard.s`
Purpose: Tests relocations to a text symbol from both kept and discardable sections in PIE-style content. Important symbols/config: `sym` in `.text`, `.dword sym` in `.data` and `.discard`. Integration/risk/study: linker must account for relocations in a discarded section without polluting output relocation state.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/protected-func.s`
Purpose: Checks `STV_PROTECTED` function treatment in shared objects. Important symbols/config: protected function `x`, `_start`, `la.got $a0, x`, data pointer `p: .quad x`. Integration/risk/study: comments say both GOT and pointer data should become non-preemptible `R_LARCH_RELATIVE`; this file supplies both reference forms.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/provide_sym.s`
Purpose: Branch-relocation test against undefined `fun1`. Important symbols/config: `main`, `%b16`, `%b21`, `%b26` branch encodings. Integration/risk/study: likely paired with linker-script `PROVIDE` logic elsewhere; here the important coverage is that all branch relocation sizes target the same symbol.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/r_larch_32_elf64.s`
Purpose: Simple 32-bit absolute relocation-in-ELF64 test. Important symbols/config: `x: .4byte x`. Integration/risk/study: forces an `R_LARCH_32` style self-reference and checks linker handling of width truncation/format rules.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-after-alignment.s`
Purpose: Stress test for multi-pass `la.pcrel` relaxation across large gaps and removed alignment NOPs. Important symbols/config: multiple `la.pcrel $t0, target`, `.p2align 10`, huge `.rept` fillers, comments with pre/post-relax addresses. Integration/risk/study: the file is almost entirely boundary engineering; study the comments because they define which instructions should relax in pass 0 vs pass 2 and which must stay expanded.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-align-discard.s`
Purpose: Verifies `R_LARCH_ALIGN` handling when section-name symbols interact with discard logic. Important symbols/config: two executable sections, `.cfi_*` directives, `break` instructions around `.p2align 5`. Integration/risk/study: combines relaxation with unwind metadata; section-name-symbol choice is the regression target.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-align-ignore-start.s`
Purpose: Ensures `.align` at section start does not synthesize NOP fill or `R_LARCH_ALIGN`. Important symbols/config: sections `aaa`, `bbb`, `ccc` with different `.align` forms. Integration/risk/study: tests assembler/linker policy distinction between section alignment and in-section executable padding.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-align.s`
Purpose: Basic alignment-relaxation test around `la.local`. Important symbols/config: label `L1`, repeated `la.local $a0, L1`, `.align 3` with different max-skip arguments. Integration/risk/study: comments describe expected deletion of synthesized `andi` NOPs and final 16-byte alignment of the last `pcaddi`.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-bound-check-tls-le.s`
Purpose: Boundary test for TLS LE relaxation when offsets exceed relaxable range. Important symbols/config: `.tbss` symbols `count1..count4`, mixed `%le_hi20_r` and `%le_hi20` sequences, TP `$r2`. Integration/risk/study: comments state offsets past `0x800` must not relax; the staged TBSS layout manufactures those offsets.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-call36-exe.s`
Purpose: Exercises `call36` relaxation in executable mode across symbol bindings/visibilities. Important symbols/config: local/global/weak defined and undefined targets, `.hidden` on selected symbols. Integration/risk/study: comments encode expected PLT vs direct outcomes; this is a matrix for non-shared linking.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-call36-so.s`
Purpose: Shared-object counterpart to the previous `call36` matrix. Important symbols/config: same binding/visibility cases plus global undefined `gud`. Integration/risk/study: expected direct-vs-PLT behavior differs in DSOs, so this file isolates symbol-preemptibility rules under `call36`.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-medium-call-1.s`
Purpose: Manual encoding form of medium-range call relaxation limits. Important symbols/config: explicit `pcaddu18i %call36(...)` + `jirl`, labels `a`/`b`/`c`/`d`, huge `.fill` spacing. Integration/risk/study: comments mark min/max relaxable offsets and overflow cases; useful for understanding raw relocation expansion before macro sugar.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-medium-call.s`
Purpose: Same reachability matrix as above using `call36` and `tail36` macros. Important symbols/config: targets `a`..`d`, large `.fill` ranges. Integration/risk/study: easier to read than the raw form; confirms macro-generated calls follow the same relax boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-section-align-overflow.s`
Purpose: Reproduces relaxation overflow caused by deleted alignment NOPs and section alignment asymmetry. Important symbols/config: `.align 3`, `.fill 0x1ffff0`, cross-section `la.local $t0, .L1`, `.t.a` and `.t.b`. Integration/risk/study: the comments explain a two-pass scenario where the first pass relaxes but the second changes PC without moving target enough, creating overflow.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-segment-max.s`
Purpose: Segment-layout overflow boundary test for `la.local`. Important symbols/config: `.text` aligned then `la.local $r12, .L1`, `.fill 0x1fbff4`, target in `.data`. Integration/risk/study: comments define “max fill with overflow”; this file is about segment alignment effects, not function logic.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-segment-min.s`
Purpose: Same segment-overflow test at the minimum overflowing size. Important symbols/config: `.fill 0x1f8000`, target `.L1` in `.data`. Integration/risk/study: paired with `relax-segment-max.s` to bracket the transition point.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-separate-code-overflow.s`
Purpose: Tests relaxation under `-z separate-code`, where `.text` and `.rodata` land in different segments. Important symbols/config: three `la.local` references to `a`/`b`/`c`, large `.fill` gaps, target `c` in `.rodata`. Integration/risk/study: comments say earlier relaxations can make a later `pcaddi` overflow once segment alignment is considered.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-so.s`
Purpose: Minimal shared-object relaxation testcase. Important symbols/config: local label `.L1`, `la.local $r12, .L1`. Integration/risk/study: isolates whether local self-reference relaxes correctly in DSO mode.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-sym-size-1.s`
Purpose: Checks that symbol size metadata survives relaxation. Important symbols/config: `_start`, `bar`, `.size _start, . - _start`, `la.pcrel $a0, bar`. Integration/risk/study: relocation rewriting must not corrupt `_start` extent.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-sym-size-2.s`
Purpose: Harder symbol-size case using explicit `R_LARCH_ALIGN` and `_start` as an alias to a local label. Important symbols/config: `.reloc ., R_LARCH_ALIGN, 60`, labels `1:`/`2:`, `.set _start, 1b`, computed `.size`. Integration/risk/study: tests that deleted alignment padding does not break alias-based symbol size accounting.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-tls-le.s`
Purpose: Canonical TLS LE relaxation testcase. Important symbols/config: `.tbss` symbol `a`, `%le_hi20_r/%le_add_r/%le_lo12_r`, comments showing two instructions deleted and store retargeted to `$r2`. Integration/risk/study: the file documents the exact before/after transform that ld is expected to perform.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-ttext.s`
Purpose: Overflow testcase where pass-0 relaxation becomes invalid after pass-1 alignment deletions. Important symbols/config: `.align 14` twice, `la.local $t2, a`, target `a` in separate text section. Integration/risk/study: comments give exact address arithmetic; this is a pass-order correctness check.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax.s`
Purpose: Basic local-vs-global address relaxation test over one data object. Important symbols/config: object `a`, `main`, `la.local`, `la.global`, loads and subtraction. Integration/risk/study: checks that both address forms resolve consistently after relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/reloc_abs_with_shared.s`
Purpose: Tests absolute relocations against data symbol `s` when linking shared. Important symbols/config: `%abs_hi20/%abs_lo12` sequence, `s` in `.data`. Integration/risk/study: absolute relocations in DSOs are usually constrained; this file exists to force that diagnostic or fallback path.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/reloc_le_with_shared.s`
Purpose: Tests TLS local-exec macro use in a shared-object context. Important symbols/config: `.tdata` symbol `s`, `la.tls.le $r4, s`. Integration/risk/study: LE model is generally invalid for DSOs, so this is likely a negative/diagnostic testcase.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/reloc_ler_with_shared.s`
Purpose: Shared-linking test for the relaxed/new LE sequence. Important symbols/config: `.tdata` symbol `s`, `%le_hi20_r/%le_add_r`. Integration/risk/study: complements the macro form above by testing raw relocations.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-addend.s`
Purpose: DT_RELR coverage with relative pointers that also have non-pointer neighboring addends. Important symbols/config: `x`, `y`, `px`, `py`, GOT loads in `_start`. Integration/risk/study: checks that relative relocation packing and addend handling stay correct for both `.quad sym` data and GOT references.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-align.s`
Purpose: DT_RELR packing test across many alignment patterns. Important symbols/config: `_start`/`foo`, aligned and unaligned clusters like `double_*`, `single_*`, and large `big` block with sparse relocatable entries. Integration/risk/study: the layout is engineered to probe bitmap grouping boundaries and transitions between literal and packed RELR forms.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-data.s`
Purpose: DT_RELR tests for symbol references in `.data` with different visibility and alignment. Important symbols/config: local/hidden/global/absolute/weak/_DYNAMIC symbols, aligned vs unaligned data sections. Integration/risk/study: comment notes unaligned sections are not packed; this file maps which reference kinds should become RELR candidates.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-discard.s`
Purpose: Ensures DT_RELR generation ignores references living in discarded sections. Important symbols/config: discarded GOT uses and discarded `.quad` references for local/hidden/global/absolute/weak/_DYNAMIC. Integration/risk/study: linker must avoid emitting live RELR state from dead input sections.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-got-start.s`
Purpose: Minimal GOT-based start-symbol reference for RELR/GOT interaction. Important symbols/config: `_start`, explicit `%got_pc_hi20/%got_pc_lo12` sequence to `_start`. Integration/risk/study: checks that self-GOT entries are formed and classified correctly.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-got.s`
Purpose: GOT reference matrix for local/hidden/global/absolute/weak/_DYNAMIC symbols. Important symbols/config: `_start`, multiple `la.got` uses, local definitions plus weak-undefined symbol. Integration/risk/study: complements data RELR tests with GOT relocation classification.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-text.s`
Purpose: DT_RELR test involving text relocations and alignment. Important symbols/config: hidden global `foo` in `.text`, `.quad foo` in code after `.p2align 5`. Integration/risk/study: combines `DT_TEXTREL` with `R_LARCH_ALIGN`, so relocation packing must not break executable-section semantics.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/start_stop.s`
Purpose: Tests synthesized `__start_SEC`/`__stop_SEC` symbols. Important symbols/config: section `sec1`, `_start`, GOT references to `__start_sec1` and `__stop_sec1`, both marked hidden. Integration/risk/study: linker must materialize those boundary symbols for a custom named section.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/syscall-0.s`
Purpose: Entry stub that calls helper `cc` and then exits via Linux syscall. Important symbols/config: `_start`, `la.global $r20, cc`, `syscall 0` with syscall number 93. Integration/risk/study: paired with `syscall-1.s`; useful for relocation and inter-file control-flow, not libc behavior.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/syscall-1.s`
Purpose: Helper function that writes `"hello world\n"` via raw syscall. Important symbols/config: `cc`, local string `.LC0`, `la.local`, syscall number 64, dangling declaration of `world`. Integration/risk/study: checks local text/data relocation plus ABI register usage for syscalls.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-le-norelax.s`
Purpose: TLS local-exec addend support test without relaxation focus. Important symbols/config: `.tdata` symbol `a`, addend `+ 0x8`, both 32-bit and 64-bit LE relocation pieces (`%le64_lo20/%le64_hi12`). Integration/risk/study: good reference for the full family of LE relocations carrying addends.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-le-relax.s`
Purpose: Same source as above but used in a relaxation-enabled scenario. Important symbols/config: identical LE addend sequences. Integration/risk/study: compares linker output under relax settings; source parity ensures only linker mode differs.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-relax-compatible-check-new.s`
Purpose: Compatibility test between new TLS LE sequence and old sequence in another object. Important symbols/config: TBSS symbol `new`, `main`, call to external `old`, `%le_hi20_r/%le_add_r/%le_lo12_r`. Integration/risk/study: validates mixed-object linking after TLS relax format changes.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-relax-compatible-check-old.s`
Purpose: Old-sequence half of the mixed TLS compatibility check. Important symbols/config: TBSS symbol `older`, function `old`, legacy `%le_hi20/%le_lo12` then `add.d $r2`. Integration/risk/study: intended to link with the previous file; compatibility, not runtime output, is the target.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tlsdesc-dso.s`
Purpose: Large matrix for TLS descriptor, GD, and IE model interactions inside a DSO. Important symbols/config: global/local/hidden TLS vars `gl*`, `lo*`, `hd*`, functions `fun_gl1`, `fun_lo`, `fun_external`, `fun_hidden`, macros `la.tls.gd/ie/desc`. Integration/risk/study: comments define expected transformations between models; this is the main study file for LoongArch TLSDESC relaxation policy.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tlsdesc_abs.s`
Purpose: Tests absolute TLSDESC macro expansion register conventions. Important symbols/config: TLS var `var`, two `la.tls.desc` invocations using `$a0` and `$t0`. Integration/risk/study: comment states expansion always uses `$a0`; this is about macro ABI, not target symbol variety.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tlsdesc_extreme.s`
Purpose: Tests two-register TLSDESC macro form and fixed scratch-register choice. Important symbols/config: `la.tls.desc $a0,$ra,var` and `la.tls.desc $t0,$t1,var`. Integration/risk/study: comment says `$a0` and `$ra` are always used regardless of operands, so this catches expansion invariants.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/uleb128.s`
Purpose: Imported-style test for linker processing of `add_uleb128/sub_uleb128` relocation pairs. Important symbols/config: two `.uleb128 Lx - Ly` encodings separated by alignment and large spaces. Integration/risk/study: linker relaxation must recompute variable-length ULEB outputs correctly when label distances change.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/undefweak_le.s`
Purpose: TLS LE access to hidden undefined weak symbol. Important symbols/config: `%le_hi20_r/%le_add_r/%le_lo12_r` against `undefweak_le`, followed by `.weak` and `.hidden`. Integration/risk/study: undefined weak TLS references are edge cases for relocation resolution and zero/null semantics.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/weak-undef-hidden.s`
Purpose: PC-relative relocation test against weak hidden undefined symbol with large addends. Important symbols/config: `la.pcrel`, `pcaddi`, `.weak/.hidden undef`, large positive and negative addends. Integration/risk/study: stresses linker treatment of hidden-weak undefineds under different PC-relative encodings.

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/weak-undef-static-pie.s`
Purpose: Static-PIE variant of weak undefined PC-relative tests. Important symbols/config: `.weak undef`, same `la.pcrel` and `pcaddi` patterns as above but without `.hidden`. Integration/risk/study: distinguishes static PIE semantics for unresolved weak references from hidden cases.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/adj-brset.s`
Purpose: Regression test for branch-offset adjustment after HC11 linker relaxation of nearby instructions. Important symbols/config: many `brclr/brset` forms across `x`, `y`, and direct/page0 modes, plus relaxed `addd _toto`. Integration/risk/study: comments are the spec; linker must retarget branch displacements as earlier instructions shrink.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/adj-jump.s`
Purpose: Similar HC11 relaxation test focused on `jmp`/`bra` and condition-code branches. Important symbols/config: forward/backward branches, many branch mnemonics, relaxable `jmp L3` and `jmp _start`. Integration/risk/study: verifies cumulative offset fixes across multiple relaxation passes.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/bug-1403.s`
Purpose: Reproducer for branch adjustment across sections during relaxation. Important symbols/config: `.relax L1`, `bra toto`, target `toto` in `.text.toto`, page0 symbol `table`. Integration/risk/study: bug was cross-section target adjustment; this file is intentionally tiny.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/bug-1417.s`
Purpose: Reproducer for a wrongly adjusted branch after unrelated group relaxation. Important symbols/config: early `bne L1`, later `.relax L2` group around `ldx #table` and `bset`. Integration/risk/study: the first branch must not move just because a later relax group shrinks.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/bug-3331.s`
Purpose: Reproducer for invalid relax-group interaction with a later page0 symbol use. Important symbols/config: `.relax L1`, `ldx #foo`/`bset`, later `std table`. Integration/risk/study: previous group must remain stable; linker should not relax it due to an unrelated direct-page opportunity.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/far-hc11.s`
Purpose: Comprehensive HC11 far-call trampoline test. Important symbols/config: `_far_bar`, `_far_foo`, `_far_no_tramp`, helper trampolines `__far_trampoline` and `__call_a16`, banked sections `.bank1`..`.bank3`. Integration/risk/study: validates generated trampolines, register preservation, and uniqueness of trampolines for banked far symbols.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/far-hc12.s`
Purpose: HC12 version of far trampoline coverage. Important symbols/config: far functions in `.bank1`..`.bank3`, `rtc` returns, local `__far_trampoline`. Integration/risk/study: same concept as HC11 but with HC12 call/rtc banked semantics and simpler trampoline body.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/link-hc12.s`
Purpose: Minimal HC12 object for architecture-compatibility link tests. Important symbols/config: `main: rts`. Integration/risk/study: intended to be mixed with HCS12 object to confirm compatible linking.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/link-hcs12.s`
Purpose: Minimal HCS12 companion object. Important symbols/config: `_start` loops around `main`. Integration/risk/study: pairs with `link-hc12.s` to test mixed-ISA compatibility.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/movw.s`
Purpose: Regression for misaligned `R_M68HC12_16B` handling with `movw`. Important symbols/config: several `movw` addressing forms using `x`, `y`, and `sp` offsets. Integration/risk/study: the relocation bug depends on operand encoding width/alignment, so the form matrix matters more than control flow.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/relax-direct.s`
Purpose: Direct-page relaxation test from extended to direct addressing. Important symbols/config: long list of relaxable data ops, branches that should also shrink, `no_relax` block with counterexamples. Integration/risk/study: comments explicitly partition relaxable vs non-relaxable cases.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/relax-group.s`
Purpose: Main HC11 `.relax` group semantics test. Important symbols/config: many `ldx/ldy` + `bset/bclr/brset/brclr` groups, wrong-use examples `w1..w5`, page0 symbol `table`. Integration/risk/study: linker must both optimize valid groups and reject/ignore malformed ones while fixing branch offsets around them.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/xgate-link.s`
Purpose: XGATE 16-bit relocation coverage with immediate expansions. Important symbols/config: `ldw`, `add`, explicit `%lo/%hi`, carry-sensitive `var6+0x104`. Integration/risk/study: checks split high/low relocation math rather than execution.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/xgate-offset.s`
Purpose: XGATE relocation test under `--xgate-ramoffset`. Important symbols/config: `ldw r1,#var`, `ldw r2,#var+0x106`. Integration/risk/study: both lines are about high/low carry correctness once a RAM offset is applied.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/xgate1.s`
Purpose: First half of XGATE branch relocation test. Important symbols/config: branches to external `linked_ad1` and `linked_ad2`, local `the_end`, data symbol `var1`. Integration/risk/study: paired with `xgate2.s`; validates cross-file branch fixups.

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/xgate2.s`
Purpose: Second half of XGATE branch relocation test. Important symbols/config: defines `linked_ad1`, `linked_ad2`, local `label1`. Integration/risk/study: supplies cross-file branch targets referenced by `xgate1.s`.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/attr-gnu-4-0.s`
Purpose: Minimal `.gnu_attribute` emitter. Important symbols/config: attribute tag 4, value 0. Integration/risk/study: used for attribute merge/diagnostic behavior.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/attr-gnu-4-1.s`
Purpose: Same as above with value 1. Important symbols/config: `.gnu_attribute 4,1`. Integration/risk/study: part of attribute compatibility matrix.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/attr-gnu-4-2.s`
Purpose: Same attribute test with value 2. Important symbols/config: `.gnu_attribute 4,2`. Integration/risk/study: kept separate so linker merging rules can be tested pairwise.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/got-1.s`
Purpose: M68K PIC/GOT access sequence compiled from C. Important symbols/config: `foo`, `_GLOBAL_OFFSET_TABLE_@GOTPC`, `a@GOT(%a5)`. Integration/risk/study: validates GOTPC setup and GOT entry relocation for variable `a`.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/isaa-mac.s`
Purpose: Architecture-attribute test for `isaa,mac`. Important symbols/config: `.arch isaa,mac`, `nop`. Integration/risk/study: linker should preserve/merge ISA attributes correctly.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/isaa-nodiv.s`
Purpose: ISA attribute test for `isaa,no-div`. Important symbols/config: `.arch isaa,no-div`. Integration/risk/study: used in attribute conflict or compatibility checks.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/isaa.s`
Purpose: Baseline `isaa` architecture tag emitter. Important symbols/config: `.arch isaa`. Integration/risk/study: reference point for attribute merges.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/isaaplus.s`
Purpose: Baseline `isaaplus` architecture emitter. Important symbols/config: `.arch isaaplus`. Integration/risk/study: part of architecture negotiation tests.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/isab-float.s`
Purpose: Architecture attribute test for `isab,float`. Important symbols/config: `.arch isab,float`. Integration/risk/study: checks float capability tagging.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/isab-nousp.s`
Purpose: Architecture attribute test for `isab,no-usp`. Important symbols/config: `.arch isab,no-usp`. Integration/risk/study: part of m68k attribute merge cases.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/isab.s`
Purpose: Baseline `isab` architecture emitter. Important symbols/config: `.arch isab`. Integration/risk/study: used in linker attribute comparison.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/merge-error-1a.s`
Purpose: Trivial object used in a merge-error scenario. Important symbols/config: single `rts`. Integration/risk/study: the interesting behavior must come from link setup, not source complexity.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/merge-error-1b.s`
Purpose: Companion trivial object for the same merge-error case. Important symbols/config: single `rts`. Integration/risk/study: pairs with `merge-error-1a.s`.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/plt1-empty.s`
Purpose: Empty function symbol definition for PLT tests. Important symbols/config: global `foo` with no body. Integration/risk/study: helps test symbol/table generation around degenerate functions.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/plt1.s`
Purpose: Simple PLT callsite generator. Important symbols/config: `bsr.l f1@PLTPC`, `f2@PLTPC`, `f3@PLTPC`. Integration/risk/study: ensures long branch-to-PLT relocations are emitted and resolved.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-def-1.s`
Purpose: TLS definition-only input. Important symbols/config: `.tbss` object `x`. Integration/risk/study: supplies a canonical TLS variable for other tests.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-gd-1.s`
Purpose: Minimal TLS GD relocation emitter. Important symbols/config: `foo`, `pea x@TLSGD(%a5)`. Integration/risk/study: tests relocation emission without GOT setup or call sequence.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-gd-2.s`
Purpose: Full TLS GD usage sequence with GOT setup and `__tls_get_addr`. Important symbols/config: `_GLOBAL_OFFSET_TABLE_@GOTPC`, `pea x@TLSGD(%a5)`, second raw `x@TLSGD` addend use. Integration/risk/study: covers both descriptor address formation and resolver call path.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-gd-3.s`
Purpose: GD relocation against hidden locally defined TLS symbol. Important symbols/config: `foo`, hidden `x` in `.tdata`, `pea x@TLSGD(%a5)`. Integration/risk/study: checks whether local visibility affects GD handling.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-gd-ie-1.s`
Purpose: Mixed GD and IE access in one function. Important symbols/config: `__tls_get_addr`, `__m68k_read_tp`, `x@TLSGD`, `x@TLSIE`. Integration/risk/study: useful for linker relaxation or GOT allocation interactions between models.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-ie-1.s`
Purpose: Pure TLS IE access sequence. Important symbols/config: GOTPC setup, `__m68k_read_tp`, `x@TLSIE(%a5)`. Integration/risk/study: isolates IE model relocation/output expectations.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-ld-1.s`
Purpose: TLS local-dynamic model with module base plus local offset. Important symbols/config: `x3@TLSLDM`, `x4@TLSLDO`, `__tls_get_addr`. Integration/risk/study: tests paired LDM/LDO relocations and ABI sequencing.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-ld-2.s`
Purpose: Standalone LDO relocation use. Important symbols/config: `x@TLSLDO`. Integration/risk/study: intended to complement a separately obtained module base.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-le-1.s`
Purpose: TLS local-exec access sequence. Important symbols/config: `__m68k_read_tp`, `x@TLSLE(%a5)`. Integration/risk/study: checks direct TP-relative access model.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-main-1.s`
Purpose: Main/start entry that references TLS IE symbol. Important symbols/config: dual symbols `main` and `_start`, GOTPC setup, `x@TLSIE(%a5)`. Integration/risk/study: likely tests executable-startup TLS relocation emission rather than function behavior.

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-no-1.s`
Purpose: Non-TLS GOT reference baseline. Important symbols/config: `x@GOT(%a5)`. Integration/risk/study: control case for comparing ordinary GOT relocation against TLS-specific ones.

## `sources/binutils-gdb/ld/testsuite/ld-mep/mep1.s`
Purpose: MeP weak-symbol call/jump relocation test with low/high memory sections. Important symbols/config: weak `bar`, `.text1`, `.text2`, both `bsr bar` and `jmp bar`. Integration/risk/study: comments note special handling only for high-memory `bsr`.

## `sources/binutils-gdb/ld/testsuite/ld-metag/external.s`
Purpose: Defines external call target for MetaG PC-relative call tests. Important symbols/config: global `external`, `nop`. Integration/risk/study: intentionally minimal dependency provider.

## `sources/binutils-gdb/ld/testsuite/ld-metag/pcrel.s`
Purpose: MetaG `CALLR` relocation test to external, global, and local symbols. Important symbols/config: `_start`, `external`, `global`, `local`. Integration/risk/study: contrasts inter-file, global same-file, and local same-file call targets.

## `sources/binutils-gdb/ld/testsuite/ld-metag/shared.s`
Purpose: PIC shared-library function using PLT, GOT, and GOTOFF addressing. Important symbols/config: `lib_func1`, `_var1@GOT`, `_local_var1@GOTOFF`, `app_func2@PLT`. Integration/risk/study: compact but realistic MetaG shared-object prologue/epilogue and data-addressing coverage.

## `sources/binutils-gdb/ld/testsuite/ld-metag/stub.s`
Purpose: Stub-generation test for far MetaG calls. Important symbols/config: `__start`, huge `.text.pad`, far target `_far`. Integration/risk/study: spacing forces a linker-generated branch stub/trampoline.

## `sources/binutils-gdb/ld/testsuite/ld-metag/stub_pic_app.s`
Purpose: PIC application-side stub test spanning local far targets and shared-library calls. Important symbols/config: `__start`, `_far`, `_lib_func`, `_far2`, `_lib_data` pointer in `_app_data`. Integration/risk/study: combines call stubs and data relocations in one app object.

## `sources/binutils-gdb/ld/testsuite/ld-metag/stub_pic_shared.s`
Purpose: Shared-object version of far-call stub generation. Important symbols/config: `__start`, `_far`, `_far2@PLT`, large pad. Integration/risk/study: isolates PIC/shared behavior without app-side data references.

## `sources/binutils-gdb/ld/testsuite/ld-metag/stub_shared.s`
Purpose: Shared library provider used with PIC app/stub tests. Important symbols/config: `_lib_func`, `_far2@PLT`, exported `_lib_data`. Integration/risk/study: supplies PLT target and shared data for cross-object stub/link checks.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-0.s`
Purpose: Minimal MIPS GNU attribute testcase. Important symbols/config: `.gnu_attribute 4,0`. Integration/risk/study: one point in the MIPS attribute-merge matrix.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-1.s`
Purpose: Same attribute tag with value 1. Important symbols/config: `.gnu_attribute 4,1`. Integration/risk/study: used for merge/compatibility diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-2.s`
Purpose: Single-float attribute case. Important symbols/config: `.module singlefloat`, `.gnu_attribute 4,2`. Integration/risk/study: ties attribute value to concrete FP module state.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-3.s`
Purpose: Soft-float attribute case. Important symbols/config: `.module softfloat`, `.gnu_attribute 4,3`. Integration/risk/study: used to test FP-mode conflicts or merges.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-4.s`
Purpose: Bare attribute value 4 case. Important symbols/config: `.gnu_attribute 4,4`. Integration/risk/study: another merge-matrix point.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-5.s`
Purpose: Attribute value 5 with concrete ISA/FP module settings. Important symbols/config: `.module mips32r2`, `.module fp=xx`, `.gnu_attribute 4,5`. Integration/risk/study: lets linker compare attribute vs module declarations.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-6.s`
Purpose: Attribute value 6 for gp/fp width combination. Important symbols/config: `.module gp=32`, `.module fp=64`. Integration/risk/study: tests ABI-capability metadata merging.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-7.s`
Purpose: Attribute value 7 with `nooddspreg`. Important symbols/config: `.module nooddspreg`. Integration/risk/study: extends FP metadata coverage.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-8.s`
Purpose: Bare attribute value 8 case. Important symbols/config: `.gnu_attribute 4,8`. Integration/risk/study: attribute-only input for merge tests.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-4-9.s`
Purpose: Bare attribute value 9 case. Important symbols/config: `.gnu_attribute 4,9`. Integration/risk/study: same role as above.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-8-0.s`
Purpose: GNU attribute tag 8 baseline. Important symbols/config: `.gnu_attribute 8,0`. Integration/risk/study: tag-8 merge test input.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-8-1.s`
Purpose: GNU attribute tag 8 value 1. Important symbols/config: `.gnu_attribute 8,1`. Integration/risk/study: pairwise compatibility input.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/attr-gnu-8-2.s`
Purpose: GNU attribute tag 8 value 2. Important symbols/config: `.gnu_attribute 8,2`. Integration/risk/study: third point in tag-8 matrix.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/binary.s`
Purpose: Raw binary payload source. Important symbols/config: `.ascii "abcdefghijklmnop"` in `.data`. Integration/risk/study: useful for binary output or objcopy-style content checks; no relocations.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compact-eh1.s`
Purpose: Compact EH frame producer with inlined LSDA and calls into helper functions. Important symbols/config: `.cfi_sections .eh_frame_entry`, `main`, `.cfi_personality_id`, `.cfi_lsda`, `.cfi_fde_data`, inline `.LLSDA3`. Integration/risk/study: exercises compact unwind entry generation plus LSDA encoding in a calling function.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compact-eh1a.s`
Purpose: Callee used by compact EH test with explicit FDE data bytes. Important symbols/config: `compact1a`, `.cfi_fde_data 0x5e,0x3,0x59,0xf1`. Integration/risk/study: validates custom compact-FDE encoding for a nontrivial body.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compact-eh1b.s`
Purpose: Second compact EH helper plus extra local function. Important symbols/config: `compact1b`, `__e22`, both with `.cfi_fde_data 0x55`. Integration/risk/study: checks multiple compact FDEs in one file.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compact-eh2.s`
Purpose: Compact EH file with no helper calls and no explicit FDE data in body. Important symbols/config: same LSDA/personality scaffolding as `compact-eh1.s`. Integration/risk/study: acts as a simpler baseline for compact EH generation.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compact-eh3.s`
Purpose: Compact EH producer that calls `compact3a` but omits callee-side FDE data. Important symbols/config: `main`, `jal compact3a`, `.cfi_fde_data 0x3,0x42`. Integration/risk/study: contrasts with `compact-eh1*` to test fallback/validation behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compact-eh3a.s`
Purpose: Helper for `compact-eh3.s` with ordinary CFI only. Important symbols/config: `compact3a`, `__e22`. Integration/risk/study: absence of `.cfi_fde_data` is the point.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1-dyn.s`
Purpose: DSO-side generator for the compressed-PLT test matrix. Important symbols/config: `.abicalls`, `.option pic2`, macro `test_one`, inclusion of `compressed-plt-1.s`, `filter = -1`. Integration/risk/study: expands dummy exported functions for every matrix case produced by the shared macro file.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1.s`
Purpose: Macro library defining the compressed/uncompressed/direct/GOT/word reference test matrix. Important symbols/config: flag constants `DC`..`LO`, `call_stub`, `test_filter`, recursive `test_all_*` macros. Integration/risk/study: this is the central manifest for the compressed-PLT family; understanding the flags is essential.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1a.s`
Purpose: Generates “compressed” call/branch/indirect references for the PLT matrix. Important symbols/config: `.set micromips` or `.set mips16`, macro `test_one` using `jal`, `bal`, `b`, `%call16`. Integration/risk/study: exercises ISA-mode-specific call relocation handling.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1b.s`
Purpose: Generates “uncompressed” direct/branch/indirect references. Important symbols/config: macro `test_one` using noncompressed `jal`, `bal`, `%call16`. Integration/risk/study: complements the previous file with nomips16/micromips callers.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1c.s`
Purpose: Generates direct `%lo(symbol)` references for every matrix symbol. Important symbols/config: `li $2,%lo(\name)`. Integration/risk/study: covers non-call reference pressure on PLT/stub generation.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1d.s`
Purpose: Generates `%got(symbol)` references for every matrix symbol. Important symbols/config: `.option pic2`, `lw $2,%got(\name)($gp)`. Integration/risk/study: forces GOT entries for the same symbol matrix.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1e.s`
Purpose: Generates `.word symbol` absolute references for the full matrix. Important symbols/config: data-only `test_all`. Integration/risk/study: provides non-code relocations against all matrix targets.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/dyn-sec64.s`
Purpose: Tests dynamic-section related relocations in a 64-bit MIPS input. Important symbols/config: `_init` with `%call16(bar)`, `_fini`, data pointer `foo: .dword bar`. Integration/risk/study: mixes init/fini sections with dynamic function/data references.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/dynamic-sections.s`
Purpose: Minimal `.dc.a` self-reference in data. Important symbols/config: global object `foo`, `.dc.a foo`. Integration/risk/study: used to check dynamic section relocation emission for absolute addresses.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/eh-frame1.s`
Purpose: Large handcrafted `.eh_frame` generator with multiple CIE/FDE styles and alignment-dependent encodings. Important symbols/config: macros `start_cie`, `start_fde`, `persaug`, `cie_zP`, `cie_zPR`, plus many emitted entries and possible `.discard` FDEs. Integration/risk/study: central testcase for CIE/FDE merging, personality encoding alignment, and discarded-section interaction.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/eh-frame5.s`
Purpose: Tests EH personality pointer relocation choices for local/hidden/global/external and indirect forms. Important symbols/config: functions `f1`..`f8`, `.cfi_personality` encodings `0x0` and `0x80`, LSDA symbol, data pointers `*_indirect_ptr`. Integration/risk/study: key distinction is whether linker emits direct relocations, GOT, or indirect references based on symbol binding/visibility.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/ehdr_start-new.s`
Purpose: Tests weak `__ehdr_start` reference in newer PIC ABI setup style. Important symbols/config: `.abicalls`, `.cplocal`, `.cpsetup`, `lw $2, __ehdr_start`. Integration/risk/study: verifies linker synthesis/availability of `__ehdr_start` under new ABI code sequences.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/ehdr_start-o32.s`
Purpose: O32 counterpart for weak `__ehdr_start`. Important symbols/config: `.cpload $25`, `lw $2, __ehdr_start`. Integration/risk/study: same symbol-availability test through classic O32 PIC setup.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/emit-relocs-1a.s`
Purpose: Tests `--emit-relocs` behavior with mergeable sections and self/data references. Important symbols/config: merge sections `.merge1`/`.merge2`/`.merge3`, labels `A`..`E`, data array of symbol pointers/addends. Integration/risk/study: linker must preserve meaningful relocations even when mergeable contents fold.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/emit-relocs-1b.s`
Purpose: Companion mergeable-content input for the same relocation-emission test. Important symbols/config: alternate strings and constants but same section structure. Integration/risk/study: paired differences create merge/fold opportunities against `emit-relocs-1a.s`.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/empty.s`
Purpose: Empty input object baseline. Important symbols/config: none. Integration/risk/study: useful for linker behavior with zero-content objects.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-call16-def.s`
Purpose: Defines three functions with protected/hidden/internal export classes. Important symbols/config: `protected_foo`, `hidden_foo`, `internal_foo`, `.xdef`, visibility directives. Integration/risk/study: provider side for `%call16` behavior under different export classes.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-call16-n32.s`
Purpose: N32 caller using `jal` to the three export-class functions. Important symbols/config: PIC prologue via `.cpsetup`, calls to `protected_foo`, `hidden_foo`, `internal_foo`. Integration/risk/study: checks how call relocations differ by symbol class in N32 ABI.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-call16-n64.s`
Purpose: N64 version of the same call matrix. Important symbols/config: `daddiu`, otherwise same structure. Integration/risk/study: ABI-width variant of the export-class test.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-call16-o32.s`
Purpose: O32 version of the same call matrix. Important symbols/config: `.cpload`, `.cprestore`, `jal` trio. Integration/risk/study: compares O32 PIC lowering with N32/N64.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-ref-f0.s`
Purpose: Reference-side test that calls `f1` and `f2` via `%call16`, with `f1` visibility configurable by `refv`. Important symbols/config: conditional `.protected/.hidden/.internal f1`, PIC call sequence in `f0`. Integration/risk/study: meant to be assembled with parameterized definitions to test caller-side visibility assumptions.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-ref-f1.s`
Purpose: Definition-side configurable export class for `f1` using `defv`. Important symbols/config: conditional visibility directives around global `f1`. Integration/risk/study: pairs with `export-class-ref-f0.s` to form a caller/definer matrix.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-ref-f2.s`
Purpose: Simple provider defining `f1` and `f2` normally. Important symbols/config: two tiny functions. Integration/risk/study: baseline provider for the reference-class tests.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-dump-1.s`
Purpose: GOT layout/dump test in 32-bit form. Important symbols/config: `%got(local)`, `%lo(local)`, `%call16(glob)`, `%call16(extern)`, hidden object `hidden`, local object `local` referencing `undef`. Integration/risk/study: exercises local, hidden, function-call, and undefined GOT entries together.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-dump-2.s`
Purpose: 64-bit/page-style counterpart to the previous GOT dump. Important symbols/config: `%got_page/%got_ofst`, `%got_disp`, 64-bit data objects. Integration/risk/study: same classification coverage with N64-style relocations.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-1.s`
Purpose: 32-bit `%got/%lo` page-sharing stress test across many addends and huge BSS objects. Important symbols/config: repeated accesses to `foo`/`bar` with varied offsets, giant `.bss.foo` and `.bss.bar`. Integration/risk/study: comments note expected page counts; linker GOT-page coalescing is the target.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-2.s`
Purpose: Same stress test using explicit `%got_page/%got_ofst`. Important symbols/config: same offset pattern and huge sections. Integration/risk/study: compares page-entry coalescing behavior between relocation styles.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-3a.s`
Purpose: Adds thousands of extra `%got` references to `foo` while also testing page sharing for `foo`/`bar`. Important symbols/config: macro `makeref`, function `f1`, `.rept 8000`. Integration/risk/study: stresses GOT size/overflow and page-entry reuse under heavy reference counts.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-3b.s`
Purpose: Heavy-reference companion focused on `bar`. Important symbols/config: `f2`, `.rept 8000 makeref bar`. Integration/risk/study: pairs with `3a` to push GOT allocation across multiple symbols.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-3c.s`
Purpose: Additional heavy-reference producer for symbol `frob`. Important symbols/config: `f3`, `.rept 8000 makeref frob`. Integration/risk/study: likely used to force GOT pressure with an undefined/other-file symbol.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-4a.s`
Purpose: Creates mergeable constant data laid out so each requested value sits on a separate page pre-merge. Important symbols/config: `.rodata.cst4`, evolving `x`/`y` constants, huge repeated filler. Integration/risk/study: provider side for page-entry reduction after merging.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-4b.s`
Purpose: References 16 mergeable constants in a way that should need at most two page entries after merge. Important symbols/config: repeated `%got_page(1f)`/`%got_ofst(1f)` around inline `.rodata.cst4` constants, large `.bss` symbol `g`. Integration/risk/study: validates page-entry coalescing across merged constant instances.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-5.s`
Purpose: Mergeable-section edge case where identical entries collapse but offset-from-`data` references must still preserve page distinctions. Important symbols/config: references to `data + y` for stepped `0x8000` offsets, giant repeated `.word 123456`. Integration/risk/study: technically out-of-section, but valuable for offset bookkeeping under merge folding.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-6.s`
Purpose: Opposite mergeable case where far-apart source instances collapse to one value and should use one page entry. Important symbols/config: repeated local label `1:` inside `.rodata.cst4` blocks, `%got_page(1f)`. Integration/risk/study: checks that original source spacing does not leak into final page accounting.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-7a.s`
Purpose: Single page-reference case for hidden `g`. Important symbols/config: `f1`, `%got_page(g)`, `%got_ofst(g)`. Integration/risk/study: one point in a four-offset page-sharing set.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-7b.s`
Purpose: Offset `g + 0x4000` case. Important symbols/config: `f2`, `%got_page(g + 0x4000)`. Integration/risk/study: used to see when a new page entry is needed.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-7c.s`
Purpose: Offset `g + 0x8000` case. Important symbols/config: `f3`, `%got_page(g + 0x8000)`. Integration/risk/study: pushes to next page boundary.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-7d.s`
Purpose: Offset `g + 0x10000` case. Important symbols/config: `f4`, `%got_page(g + 0x10000)`. Integration/risk/study: final offset in the set.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-7e.s`
Purpose: Provider of hidden large BSS symbol `g` for the 7a-7d page tests. Important symbols/config: hidden `g`, `.space 0x800000`. Integration/risk/study: makes page-distance meaningful while keeping symbol non-preemptible.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-vers-1a.s`
Purpose: Versioned-symbol GOT test consumer. Important symbols/config: `.abicalls`, `.word foo`. Integration/risk/study: paired with a versioned provider to see how symbol versioning affects relocations.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-vers-1b.s`
Purpose: Versioned symbol provider. Important symbols/config: `.symver foo2,foo@@V2`, global object `foo2`. Integration/risk/study: supplies default version `foo@@V2` for the previous reference.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/gp-disp-sym.s`
Purpose: Direct `_gp_disp` symbol relocation test. Important symbols/config: `foo`, `%hi(_gp_disp)` and `%lo(_gp_disp)`. Integration/risk/study: checks linker treatment of the GP displacement symbol outside macro wrappers.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/gp-hidden-lib.s`
Purpose: Data reference to `_gp` in a shared-library style object. Important symbols/config: object `bar`, `.dc.a _gp`. Integration/risk/study: useful for hidden GP symbol semantics.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/gp-hidden-ver.s`
Purpose: Data references to both versioned symbol `bar` and `_gp`. Important symbols/config: object `foo`, two `.dc.a` entries. Integration/risk/study: combines GP handling with symbol version resolution.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/gp-hidden.s`
Purpose: Baseline data references to `foo` and `_gp`. Important symbols/config: object `blah`, `.dc.a foo`, `.dc.a _gp`. Integration/risk/study: tests whether `_gp` stays hidden/internal as expected.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/hash1.s`
Purpose: Minimal exported function for hash-table/linker symbol tests. Important symbols/config: global `foo`, `jr $ra`. Integration/risk/study: content is unimportant; symbol presence is.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jal-global-overflow.s`
Purpose: Tests `jal` relocation overflow and symbol classification for global entries/alternate entry points. Important symbols/config: `foo`, `afoo`, `bar`, `abar`, `.org` spacing, `jal symbol-8`. Integration/risk/study: crafted layout makes some targets out of range; global/aent variants matter to diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jal-local-overflow.s`
Purpose: Local-symbol counterpart to the previous overflow test. Important symbols/config: same layout but `afoo`/`abar` are not global. Integration/risk/study: lets linker distinguish local overflow handling from global cases.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jalbal.s`
Purpose: RM9000 optimization test where in-range `jal` may convert to `bal`. Important symbols/config: `s1`, `s2`, `s3`, large `.space 0x1fff8`. Integration/risk/study: both forward and backward call distances are engineered around the conversion boundary.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jaloverflow-2.s`
Purpose: Confirms `jal` relocations against undefined weak symbols are not treated as overflow. Important symbols/config: weak `foo`, function `start`. Integration/risk/study: semantic nullability of weak undef should suppress hard overflow failure.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jaloverflow.s`
Purpose: Pure out-of-range `jal` overflow testcase. Important symbols/config: `start` self-calls after the section is linked high. Integration/risk/study: comments state link address makes the call overflow.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jalx-1.s`
Purpose: Tests `jalx` across microMIPS and regular MIPS mode boundary. Important symbols/config: `test` in micromips mode, `test1` in nomicromips mode. Integration/risk/study: linker must preserve ISA-mode transfer semantics.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jalx-2-ex.s`
Purpose: External non-microMIPS callee for mixed-mode call test. Important symbols/config: `external_function`, full ABI32 frame metadata. Integration/risk/study: pairs with `jalx-2-main.s`.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jalx-2-main.s`
Purpose: Main program that calls microMIPS internal and external functions plus `printf`. Important symbols/config: microMIPS `internal_function`, `main`, string `$LC0`, `jal` calls to both internal and external targets. Integration/risk/study: linker must choose ordinary `jal` vs `jalx` style transfers correctly across ISA modes.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jalx-2-printf.s`
Purpose: Dummy microMIPS `printf` implementation for the mixed-mode call test. Important symbols/config: function `printf`, ABI32 frame, `jraddiusp`. Integration/risk/study: local provider so only mode-switching behavior is under test.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jr-to-b-1.s`
Purpose: Tests whether a resolved `jr`/`jalr` call pattern to non-MIPS16 target can simplify to direct branch/call. Important symbols/config: function `s`, caller `t`, `%got(s)`, `R_MIPS_JALR` reloc on `jr $25`. Integration/risk/study: linker examines the explicit relocation to decide whether control transfer can be shortened.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jr-to-b-2.s`
Purpose: Same as above but target `s` is MIPS16. Important symbols/config: `.set mips16` for `s`, nomips16 PIC caller `t`. Integration/risk/study: mode bit should inhibit unsafe simplification.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jr.s`
Purpose: Minimal return-only object. Important symbols/config: `jr $31`. Integration/risk/study: baseline function body for trivial link tests.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips-hi16-orphan-addend.s`
Purpose: Regression test for orphaned HI16-like relocations with large addends across normal, DTPREL, and TPREL forms. Important symbols/config: `fun1`, `fun2`, `%hi/%lo`, `%dtprel_hi/lo`, `%tprel_hi/lo`. Integration/risk/study: comments note function-name oddities; key risk is matching HI relocations with the correct LO/addend partner.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips-hilo.s`
Purpose: Data-layout source for MIPS hi/lo relocation tests. Important symbols/config: `big_external_data_label`, `small_external_data_label`, large `.fill` and alignment. Integration/risk/study: no code here; just symbol placement at very different offsets/sizes.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-1a.s`
Purpose: Minimal MIPS16-ish function provider. Important symbols/config: label `foo1`, `jr $31`. Integration/risk/study: likely linked with a sibling to test mode bits/symbol tables.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-1b.s`
Purpose: Companion tiny function `foo2`. Important symbols/config: `jr $31`. Integration/risk/study: same role as `mips16-1a.s`.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-branch.s`
Purpose: Branch-to-MIPS16 target distance test. Important symbols/config: global `bar` defined after `.space 0x1000`, `bar` marked `.set mips16`. Integration/risk/study: linkers must preserve ISA-bit semantics in branch relocations.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-call-global-1.s`
Purpose: MIPS16 caller of one MIPS16 and one non-MIPS16 global function. Important symbols/config: `__start`, `jal x+8`, `jal y+8`, MIPS16 save/restore prologue. Integration/risk/study: tests global-call thunking and ISA-mode interop.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-call-global-2.s`
Purpose: Provides MIPS16 callee `x`. Important symbols/config: `.set mips16`, global `x`. Integration/risk/study: used with the previous caller.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-call-global-3.s`
Purpose: Provides non-MIPS16 global `y` and local `z`. Important symbols/config: `.set nomips16`, trailing `.space 8`. Integration/risk/study: complements `x` to test mixed global calls.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-fp-stub-1.s`
Purpose: Tests generated call stub for invoking a floating-point function from MIPS16 code. Important symbols/config: explicit `__call_stub_fp_foo`, FP register moves `mtc1/mfc1`, MIPS16 `main` calling `foo`. Integration/risk/study: ABI translation between integer-argument registers and FP calling convention is the core issue.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-fp-stub-2.s`
Purpose: Tests function-entry stub for a MIPS16 FP-taking function callable from non-MIPS16 code. Important symbols/config: `__fn_stub_foo`, MIPS16 `foo`, `__fn_local_foo = foo`. Integration/risk/study: opposite direction of the previous file.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-hilo.s`
Purpose: Empty placeholder for a MIPS16 hi/lo testcase. Important symbols/config: none visible. Integration/risk/study: any interesting behavior must be driven by external assembly options or link setup.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-intermix-1.s`
Purpose: Large mixed-mode caller exercising many signatures between MIPS32 and MIPS16 functions. Important symbols/config: `_start`, repeated calls to `m32_*`, `m16_*`, `f32`, `f16`, double-precision register handling. Integration/risk/study: this is the driver for the intermix suite; call ABI, stub insertion, and return-value marshalling all matter.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-intermix-2.s`
Purpose: Massive provider file defining the many `m32_*`, `m16_*`, stub, and helper functions used by the intermix test. Important symbols/config: alternating `.set nomips16`/`.set mips16`, many `.mips16.fn.*` and `.mips16.call.*` stubs, functions `f32` and `f16`. Integration/risk/study: this is the suite’s ABI encyclopedia; the repetitive structure intentionally spans many return/argument combinations rather than implementing real algorithms.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-local-stubs-1.s`
Purpose: Generates local MIPS16 call/fn/fp stubs plus callers in both ISA modes. Important symbols/config: macros `makestub`, `makestubs`, `makecaller`, functions `caller1`/`caller2`. Integration/risk/study: checks which local stubs survive and how callers reference them.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-1-dummy.s`
Purpose: Dummy external function provider for MIPS16 PIC stub tests. Important symbols/config: macro `dummyfn`, exports `extern1`..`extern4`. Integration/risk/study: keeps cross-file symbol resolution simple.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-1.inc`
Purpose: Macro library for MIPS16 PIC/local-stub test families. Important symbols/config: stub constructors `stub/lstub/hstub/gstub`, address-load macros `la_noshared` and `la_shared`, PIC prologue/call/epilogue helpers, `callpic` and `jals`. Integration/risk/study: central to understanding files `1a/1b/2a/2b`; it encodes when local vs hidden vs global stubs should be dynamic or direct.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-1a.s`
Purpose: Main matrix producer for MIPS16 PIC/local-stub retention rules. Important symbols/config: many `decl unused*`/`decl used*` cases covering local/hidden/global and MIPS16 vs non-MIPS16 call styles. Integration/risk/study: comments are the specification; the file is intentionally exhaustive rather than executable.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-1b.s`
Purpose: Second translation unit referencing some symbols declared in `1a`. Important symbols/config: `callpic`/`jals` on selected `unused*` and `used*` names, `_start`. Integration/risk/study: forces cross-file stub visibility/retention decisions.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-2a.s`
Purpose: Tests which MIPS16 PIC stubs must remain when referenced by absolute relocations or PIC calls. Important symbols/config: multiple `lstub/hstub/gstub` declarations, MIPS16 `foo`, data `.word` references. Integration/risk/study: mixes code and data references because stub GC rules differ.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-2b.s`
Purpose: Companion object adding more PIC calls and absolute references. Important symbols/config: MIPS16 `bar`, data `.word used3/used5`. Integration/risk/study: cross-file consumers ensure hidden/global stubs are retained when needed externally.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-3.inc`
Purpose: Macro library for `.mips16.call` and `.mips16.call.fp` stub tests. Important symbols/config: `test_call`, `call_stub`, `call_fp_stub`, plus `lstub/hstub/gstub`. Integration/risk/study: models explicit stub sections rather than linker-generated ones.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-3a.s`
Purpose: First half of explicit `.call`/`.call.fp` stub matrix. Important symbols/config: hidden/local/global providers in MIPS16 or nomips16 mode, generated stubs for `unused*`, `used*`, `extern*`. Integration/risk/study: checks how explicit stub sections bind to local vs external definitions.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-3b.s`
Purpose: Second half of the explicit stub matrix. Important symbols/config: additional `call_stub` and `call_fp_stub` uses. Integration/risk/study: supplies cross-file references to the symbols introduced in `3a`.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-4a.s`
Purpose: Tests odd case where a MIPS16 function stub is defined in a different file than the real function. Important symbols/config: `.mips16.fn.f1` stub with `R_MIPS_NONE` to `f1`, dummy exported `f2` and `f3`. Integration/risk/study: linker should still connect stub and implementation meaningfully.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-4b.s`
Purpose: Provides versioned MIPS16 implementation `f1@@V1`. Important symbols/config: `_f1`, `.symver _f1,f1@@V1`, `.set mips16`. Integration/risk/study: pairs with `4a` to test versioned stub linkage.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-4c.s`
Purpose: Defines explicit call stubs for `f2` and `f3` and calls them from MIPS16 `_start`. Important symbols/config: `.mips16.call.f2`, `.mips16.call.fp.f3`, MIPS16 `jal f2/f3`. Integration/risk/study: tests linker interpretation of preexisting call-stub sections.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mode-change-error-1a.s`
Purpose: Caller-side negative test for illegal mode-changing branches. Important symbols/config: nomips16 `main`, two `j doit`. Integration/risk/study: paired with a MIPS16 callee to provoke linker diagnostics for ordinary jumps across ISA modes.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mode-change-error-1b.s`
Purpose: MIPS16 callee side of the mode-change error test. Important symbols/config: MIPS16 `doit` with standard frame metadata. Integration/risk/study: source itself is valid; the mismatch with `1a` is the point.
