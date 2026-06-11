## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z16.s`
- **Purpose:** Negative MC test for `llvm-mc -triple s390x-linux-gnu -mcpu=z16`; it verifies assembler diagnostics for unsupported facility-gated instructions and malformed operands/addressing on z16-targeted SystemZ assembly.
- **Important configuration:** The `RUN` lines use `not llvm-mc ... 2> %t` and `FileCheck < %t %s`, so the file is asserting stderr diagnostics, not encoding output. `#CHECK:` lines pin exact error classes and the rejected source line.
- **Key coverage:** Large groups of instructions are expected to fail with feature requirements such as `miscellaneous-extensions-4`, `concurrent-functions`, `message-security-assist-extension12`, `vector-enhancements-3`, and `vector-packed-decimal-enhancement-3`. Separate clusters validate immediate ranges, displacement ranges, and “invalid use of indexed addressing”.
- **Dependencies:** Relies on the SystemZ MC parser, feature predicates for z16, operand/range validators, and FileCheck’s ordered matching.
- **Integration role:** This is regression coverage for backend feature gating and operand parsing across scalar, crypto, control, and vector/vector-decimal instruction families. It helps ensure new instruction additions do not silently become accepted for the wrong CPU level.
- **Risks:** The file is very broad and string-literal-driven; small wording changes in diagnostics or instruction formatting can break many checks. Because many mnemonics are grouped by facility, a backend bug can produce high blast radius.
- **Study notes:** Read it as a catalog of z16-visible “must reject” cases: first facility gating, then address-form checks, then immediate-field bounds. The vector section is especially useful for seeing which q-form and decimal/vector-enhancement instructions are intentionally unavailable.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z17.s`
- **Purpose:** Negative MC test for `-mcpu=z17`, focused less on facility absence and more on operand-shape/range validation for instructions that are otherwise available at this CPU level.
- **Important configuration:** Same `not llvm-mc` + `FileCheck` stderr pattern as other MC tests. Every block pairs one instruction family with several invalid forms.
- **Key coverage:** `cal/calg/calgf` reject indexed addressing and 12-bit displacement overflow; `kimd/klmd` reject invalid immediates; `lx*`, `llx*`, and `pfcr` validate signed displacement limits and non-indexed addressing; vector and packed-decimal instructions such as `vcvbq`, `vcvdq`, `vd*`, `vdl*`, `veval`, `vr*`, `vrl*`, `vtp`, `vtz` validate nibble/byte/immediate ranges.
- **Dependencies:** SystemZ instruction definitions for z17, operand-class/range checkers, and FileCheck’s sequential error matching.
- **Integration role:** Acts as a “newest architecture sanity” negative suite: once feature gating is removed, operand validation still has to remain strict.
- **Risks:** Because the file assumes these instructions are recognized on z17, a feature-table regression could flip failures from `invalid operand` to `instruction requires ...`, changing test intent. Immediate-boundary values are easy to mistype and hard to audit by inspection.
- **Study notes:** Compared with `insn-bad-z16.s`, this file is useful for separating “unsupported instruction” behavior from “supported mnemonic, bad operands” behavior.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z196.s`
- **Purpose:** Negative MC coverage for Linux SystemZ at `-mcpu=z196` and alias `-mcpu=arch9`, validating both unsupported facilities and a very wide set of operand/register-pair constraints.
- **Important configuration:** Two `RUN` lines ensure both CPU spellings behave identically. The test is entirely stderr-driven through `FileCheck`.
- **Key coverage:** The file spans floating-point conversion/rounding instructions (`cdf*`, `cxf*`, `fidbra`, etc.), execution-hint and transactional-execution instructions (`bpp`, `bprp`, `etnd`, `tabort`, `tbegin`, `tbeginc`, `tend`), message-security register-pair instructions (`kmctr`, `kmf`, `kmo`), numerous load/store/ALU forms with 20-bit displacement checks, and feature-gated instructions such as `dfp-zoned-conversion`, `enhanced-dat-2`, `processor-assist`, `miscellaneous-extensions`.
- **Dependencies:** SystemZ MC parser, branch offset validators, floating-point register-pair rules, facility-feature tables, and FileCheck.
- **Integration role:** This is a major regression net for pre-zEC12 architecture behavior. It ties together disparate backend subsystems: branch relocation bounds, addressing modes, register pairing, facility gating, and mnemonic availability.
- **Risks:** Extremely large surface area makes it brittle and harder to refactor. Many checks depend on exact diagnostic categories like `invalid register pair` versus `invalid operand`; backend changes in validation ordering can cascade.
- **Study notes:** Best read by category, not linearly: floating-point convert/round group, crypto pair rules, load/store-and-test addressing group, then transactional/execution-hint feature gates. The repeated boundary values expose common SystemZ immediate widths: 4-bit, 12-bit, 20-bit signed, 16-bit signed, and branch-offset classes.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zEC12.s`
- **Purpose:** Negative MC test for `-mcpu=zEC12` and `-mcpu=arch10`, primarily checking that later facilities and vector instruction sets are rejected, while also validating operand rules for instructions introduced around this generation.
- **Important configuration:** Dual `RUN` lines assert CPU alias consistency. FileCheck matches exact stderr text and the rejected assembly form.
- **Key coverage:** Early blocks validate `bpp`/`bprp` operand and offset bounds, packed/zoned DFP conversions (`cdzt`, `cxzt`, `czdt`, `czxt`) including length-in-address syntax, conditional-load/test instructions (`clgt`, `clt`, `crdte`), transactional/execution/security instructions (`niai`, `ntstg`, `ppa`, `ppno`, `tabort`, `tbegin`, `tbeginc`), and then a very large vector block where essentially every mnemonic is expected to fail with `instruction requires: vector`.
- **Dependencies:** SystemZ parser support for z/OS-like address-length syntax even on Linux triple, DFP conversion operand validation, vector facility feature flags, and FileCheck.
- **Integration role:** This file is both a feature-boundary marker for “pre-vector” zEC12 and a parser testbed for special operand syntaxes that should still produce precise diagnostics even when the instruction is otherwise unavailable on older hardware.
- **Risks:** The vector coverage is exhaustive but repetitive; it is strong for regression detection but expensive to maintain when diagnostic wording changes. Several address-form checks depend on parser error precedence (`missing length`, `invalid operand`, `unknown token`, `invalid use of indexed addressing`).
- **Study notes:** The file naturally splits into two halves: first, nuanced operand parsing for DFP/conditional/transactional instructions; second, a bulk “vector facility absent” denylist. It is a good map of which mnemonics first become legal only after zEC12.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z13.s`
- **Purpose:** z/OS-specific negative mnemonic-availability test for `-triple s390x-ibm-zos -mcpu=z13` and `arch11`.
- **Important configuration:** Uses HLASM-style comment markers (`*`) instead of `#`, matching z/OS assembler syntax. `CHECK-COUNT-6` asserts six consecutive `invalid instruction` diagnostics per condition-code suffix family.
- **Key coverage:** Rejects z/OS conditional-load/store mnemonic aliases with suffixes like `he`, `le`, `lh`, `nhe`, `nle`, `nlh` across `loch*`, `locgh*`, `locfh*`, and `stocfh*` forms.
- **Dependencies:** z/OS dialect parsing in LLVM MC, SystemZ mnemonic tables for platform-specific aliases, FileCheck count matching.
- **Integration role:** Guards the z/OS-specific mnemonic namespace so newer alias spellings do not leak into z13/arch11 targets.
- **Risks:** These are pure mnemonic-availability checks, so they are sensitive to alias-table changes but not operand validation. Because many instructions differ only by suffix, accidental typo or copy/paste errors are hard to spot.
- **Study notes:** This file is useful for understanding that z/OS has extra mnemonic forms beyond Linux/SystemZ syntax, and those aliases are CPU-level gated separately from core instruction encodings.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z14.s`
- **Purpose:** Minimal z/OS negative test for `z14`/`arch12`, ensuring several branch-condition alias mnemonics are still invalid.
- **Important configuration:** Same z/OS `llvm-mc` + `FileCheck` stderr pattern; each case expects `error: invalid instruction`.
- **Key coverage:** Rejects `binle`, `binhe`, `bilh`, `binlh`, `bihe`, `bile`.
- **Dependencies:** z/OS mnemonic parser and alias tables.
- **Integration role:** Small regression guard around branch alias introduction timing on z/OS.
- **Risks:** Low structural coverage; if alias behavior changes more broadly, this file may only catch a narrow slice.
- **Study notes:** This is essentially a spot-check file, unlike the broader Linux negative suites.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z15.s`
- **Purpose:** z/OS negative mnemonic test for `z15`/`arch13`, focused on `selr*`/`selfhr*`/`selgr*` conditional-select alias families.
- **Important configuration:** `CHECK-COUNT-3` groups three invalid-instruction diagnostics per suffix family.
- **Key coverage:** Rejects `nle`, `nhe`, `nlh`, `lh`, `he`, `le` suffixed select-register aliases.
- **Dependencies:** z/OS dialect mnemonic tables and FileCheck count semantics.
- **Integration role:** Prevents unsupported z/OS select-alias mnemonics from being accepted too early on z15-era targets.
- **Risks:** Like the other z/OS alias files, it only validates recognition, not operand semantics. The repetitive structure is easy to maintain but easy to mis-edit.
- **Study notes:** Compare with `insn-bad-zos-z13.s` and `insn-bad-zos-z196.s`; together they show a matrix of z/OS-only alias gating by CPU generation.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z196.s`
- **Purpose:** z/OS negative mnemonic-availability test for `z196`/`arch9`, covering older-generation absence of several conditional-load/store aliases.
- **Important configuration:** Again uses HLASM comments and `CHECK-COUNT-6` blocks to enforce exact counts of `invalid instruction`.
- **Key coverage:** Rejects `locr*`, `locgr*`, `loc*`, `locg*`, `stoc*`, `stocg*` alias families for suffixes `he`, `le`, `lh`, `nhe`, `nle`, `nlh`.
- **Dependencies:** z/OS-specific alias parsing and FileCheck.
- **Integration role:** Complements Linux tests by covering platform-specific mnemonic spellings that are not necessarily shared with GNU-style SystemZ assembly.
- **Risks:** Because all failures are `invalid instruction`, the test will not help diagnose finer-grained parser regressions once aliases become recognized.
- **Study notes:** This file is essentially a compatibility fence around z/OS mnemonic sugar, not instruction encoding behavior.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos.s`
- **Purpose:** Baseline z/OS negative test for `z10`/`arch8`, asserting that a large set of newer branch/jump/compare-and-branch mnemonic aliases are unavailable.
- **Important configuration:** `CHECK-COUNT-22` is used repeatedly to validate whole families of invalid instructions under each condition-code suffix. All checks are for `error: invalid instruction`.
- **Key coverage:** Rejects `jg*` jumps, `br*`/`b*` branches, compare-and-branch forms like `crj*`, `cgrj*`, `cij*`, `cgij*`, `clrj*`, `clgrj*`, and compare/trap forms like `crt*`, `cgrt*`, `cit*`, `clgit*` for suffix families `nle`, `nhe`, `nlh`, `lh`, `he`, `le`.
- **Dependencies:** z/OS mnemonic alias tables, condition-code suffix handling, FileCheck count matching.
- **Integration role:** Serves as the broad “old z/OS target must not accept modern alias mnemonics” regression suite.
- **Risks:** Heavy reliance on counted invalid-instruction groups means a single newly-accepted alias can shift intent quickly; there is also at least one visually suspicious repeated mnemonic (`clgijnle` appears inside the `nhe` block), so copy/paste mistakes are a maintenance hazard.
- **Study notes:** This file is best viewed as a mnemonic taxonomy test. It documents how many user-facing z/OS aliases exist for condition-code branches and compare/trap instructions, and which CPU floor they require.
