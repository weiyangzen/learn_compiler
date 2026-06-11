## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-6xx.s`
- Purpose: MC encoding regression test for PowerPC 6xx-only instructions, run in both `powerpc64` and `powerpc64le` modes via `llvm-mc --show-encoding` and checked with `FileCheck`.
- Important symbols/configuration: exercises `mfibatu/mfibatl/mtibatu/mtibatl`, `mfdbatu/mfdbatl/mtdbatu/mtdbatl`, and `tlbld/tlbli`; the immediate slot/index values `0..3` are explicitly enumerated.
- Dependencies: depends on LLVM MC’s PowerPC parser/printer and correct big-endian vs little-endian byte emission; FileCheck patterns encode the expected byte order reversal.
- Integration role: validates assembler-side encoding tables for BAT and TLB-management opcodes on the 6xx family, which is ABI/toolchain-relevant for low-level firmware and kernel code.
- Risks: coverage is narrow and positive-only; it checks exact encodings for selected register/index combinations but not operand rejection, aliases, or disassembly round-trips.
- Study notes: the file is structured as paired BE/LE assertions for the same logical opcode, making it useful for spotting which bits vary with BAT index versus opcode family.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-ISA31-pcrel-reloc.s`
- Purpose: relocation test for ISA 3.1 PC-relative prefixed addressing, verifying that `@pcrel` and `@got@pcrel` lower to `R_PPC64_PCREL34` and `R_PPC64_GOT_PCREL34`.
- Important symbols/configuration: runs `llvm-mc -filetype=obj` for both `powerpc64le` and `powerpc64`, then `llvm-readobj -r`; key symbols are local function `local`, external-style function `external`, local object `locvalue`, and unresolved `evalue`.
- Dependencies: depends on assembler object emission, relocation selection, ELF64 PowerPC relocation naming, and FileCheck matching of both stderr (`MC-NOT: error: invalid variant`) and relocation dumps.
- Integration role: bridges parser/assembler semantics with ELF relocation records, so it is more linker/object-format focused than pure encoding tests.
- Risks: relocation offsets are asserted at `0x0` and `0x20`, so unrelated layout changes in emitted function bodies could break the test; it does not validate final linked code generation.
- Study notes: `plwa 3, locvalue@PCREL(0), 1` covers direct PC-relative access, while `pld 3, evalue@got@pcrel(0), 1` plus `lwa 3, 0(3)` models GOT-indirect access.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-ISA31.s`
- Purpose: large ISA 3.1 encoding conformance suite for prefixed instructions, MMA/matrix ops, new vector/scalar ops, hash/wait/sync forms, and extended mnemonics, again checked in BE and LE modes.
- Important symbols/configuration: heavily exercises prefixed load/store and immediate forms such as `plxv/plxvp/pstxv/paddi/pli/pld/plwa`; matrix/vector families like `pmxvf*`, `xvf*`, `xvi*`, `xxeval`, `xxpermx`, `xxblendv*`; newer control/data ops like `setbc`, `hashst/hashchk`, `wait`, `sync`, and alias forms like `pla`, `psubi`.
- Dependencies: depends on `llvm-mc --show-encoding`, PowerPC ISA 3.1 feature support, prefixed 8-byte instruction encoding logic, operand-range handling for large immediates, and FileCheck’s multi-line `CHECK-*-SAME` matching.
- Integration role: this is the main assembler regression net for ISA 3.1 opcode tables and mnemonic aliases, especially where encodings span 64-bit prefixed forms or have many closely related variants.
- Risks: the file is very broad but still mostly positive-path; visible check-prefix typos such as `CECHK-LE-SAME` can silently weaken coverage, and the density of near-duplicate cases makes maintenance error-prone.
- Study notes: useful subthemes are boundary testing of prefixed immediates (`8589934591`, `-8589934592`, `4294965249`), opcode-family deltas between base and suffixed forms (`pp/pn/np/nn`), and alias-to-canonical mappings (`pla -> paddi`, `pause_short -> wait 2 0`, `hwsync/wsync/ptesync -> sync variants`).

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-bookII.s`
- Purpose: encoding test for Book II cache-management, synchronization, reservation/atomic, time-base, and related extended mnemonic instructions.
- Important symbols/configuration: covers cache ops (`icbi`, `icbt`, `dcbt*`, `dcbtst*`, `dcbz`, `dcbst`, `dcbf/dcbfl/dcbflp`), sync/barrier ops (`isync`, `sync`, `eieio`, `mbar`, `wait*`), reservation instructions (`lbarx/lharx/lwarx/ldarx/lqarx`, `stwcx./stdcx./stqcx.`), atomic-table forms (`lwat/ldat/stwat/stdat`), and time-base accessors (`mftb`, `mftbl`, `mftbu`, `mttbl`, `mttbu`).
- Dependencies: depends on `llvm-mc` encoding support for both canonical mnemonics and aliases, plus FileCheck verification of endian-swapped byte order.
- Integration role: validates low-level synchronization/cache-control instructions that kernels, runtimes, and atomics implementations rely on, especially alias normalization and operand defaults.
- Risks: some operations are marked `FIXME` and therefore untested (`stbcx.`, `sthcx.`); the file also relies on defaulted operands like omitted third/fourth args, so parser behavior changes could affect many checks.
- Study notes: a recurring pattern is alias equivalence, e.g. `dcbtct` and `dcbtds` collapsing to `dcbt`, `msync/hwsync/lwsync/ptesync` collapsing to specific `sync` encodings, and omitted reservation hints defaulting to zero.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-bookIII.s`
- Purpose: Book III privileged/system-instruction encoding test for MSR/SPR access, SLB/TLB management, return-from-interrupt variants, interrupt-enable writes, PMR access, and a few cache/TLB helper ops.
- Important symbols/configuration: exercises `hrfid`, `mtmsr/mtmsrd/mfmsr`, `mfsprg/mtsprg` and specialized aliases `mfsprg4..7` / `mtsprg4..7`, system registers like `dec`, `pvr`, `sdr1`, `srr0/1`, SLB ops (`slbie/slbmte/slbmfee/slbmfev/slbia/slbfee.`), TLB ops (`tlbsync`, `tlbiel`, `tlbie`, `tlbilx*`, `tlbre`, `tlbwe`, `tlbivax`, `tlbsx`), and PMR ops (`mfpmr/mtpmr`).
- Dependencies: depends on assembler recognition of privileged mnemonics and alias spellings, and on FileCheck for endian-sensitive byte assertions.
- Integration role: protects encoding tables for privileged instructions used by OS, hypervisor, and firmware code, where operand bit placement is easy to regress.
- Risks: the `NOT-CHECK-*` comments around generic `mtsprg` forms mean those lines are present as documentation/examples but are not actually asserted; the test does not check error behavior for invalid SPR numbers or privilege restrictions.
- Study notes: this file is especially useful for understanding how LLVM models convenience aliases around SPR numbers 260-263 and how single-operand forms like `tlbilxva %r5` imply a zero first register.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-dfp.s`
- Purpose: decimal floating-point encoding suite covering arithmetic, comparisons, quantization/rounding, conversions, encoding/decoding helpers, shifts, and test/classify instructions.
- Important symbols/configuration: key families include arithmetic (`dadd/dsub/dmul/ddiv` and `*q` forms), comparisons (`dcmpu/dcmpo`), quantize/round (`dquai/dqua/drrnd/drint*`), conversions (`dctdp/dctqpq/drsp/drdpq/dcffix/dctfix/dcffixqq/dctfixqq`), digit/exponent helpers (`ddedpd/denbcd/dxex/diex`), decimal shifts (`dscli/dscri`), and tests (`dtstdc/dtstdg/dtstex/dtstsf/dtstsfi`).
- Dependencies: depends on DFP opcode support in `llvm-mc`, correct dotted-form record-bit encoding, and BE/LE byte-order verification through FileCheck.
- Integration role: acts as assembler regression coverage for the DFP ISA subset, which matters for compilers/toolchains targeting hardware decimal arithmetic and for preserving exact opcode mappings.
- Risks: broad opcode coverage, but still mostly a spot-check matrix; it does not validate semantic constraints beyond encodability, nor interactions with rounding modes/status flags at execution time.
- Study notes: the repeated base vs `q` vs dotted-form structure makes it easy to compare opcode-field changes across closely related instructions.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-e500.s`
- Purpose: minimal encoding test for e500/e500mc-specific return-from-exception instructions.
- Important symbols/configuration: checks `rfdi` and `rfmci` under both big-endian and little-endian triples.
- Dependencies: depends on PowerPC MC support for the e500 core instruction subset and FileCheck byte matching.
- Integration role: serves as a narrow regression guard for a core-family-specific opcode area that is separate from the larger Book II/III suites.
- Risks: extremely small scope; it only covers two instructions and one operandless form each, so family-specific regressions elsewhere would not be caught here.
- Study notes: `rfdi` and `rfmci` are useful anchor cases for distinguishing e500-specific privileged return instructions from the Book III `rfi/rfci` family.
