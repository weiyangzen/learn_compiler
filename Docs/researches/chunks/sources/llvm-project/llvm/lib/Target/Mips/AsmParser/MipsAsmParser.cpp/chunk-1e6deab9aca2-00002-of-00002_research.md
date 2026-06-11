## `sources/llvm-project/llvm/lib/Target/Mips/AsmParser/MipsAsmParser.cpp`

This chunk implements much of the MIPS target-specific assembler directive parsing for LLVM MC. It translates parsed directives into target streamer calls, mutates assembler/subtarget feature state, validates ABI/ISA restrictions, and registers the parser for MIPS target variants.

Important symbols and behavior:
- `.set` handling is centralized in `parseDirectiveSet()`, dispatching options such as `arch`, `mips0`, ISA levels, `micromips`, `dsp`, `msa`, `softfloat`, `hardfloat`, `crc`, `virt`, and `ginv`.
- `parseSetArchDirective()` accepts `.set arch=<name>` and maps user spellings like `octeon`, `octeon+`, and `r4000` to feature names before calling `selectArch()`.
- `parseSetFeature()` sets feature bits or selects an architecture, then emits the matching streamer directive.
- PIC/global-pointer directives include `.cpadd`, `.cpload`, `.cplocal`, `.cprestore`, `.cpsetup`, and `.cpreturn`.
- Procedure metadata directives include `.ent`, `.end`, `.frame`, `.mask`, and `.fmask`, maintaining `CurrentFn`, `IsCpRestoreSet`, and frame/save metadata.
- ABI/module directives are handled by `parseDirectiveModule()` and `parseDirectiveModuleFP()`, updating module feature bits and synchronizing ABI flags through `getTargetStreamer().updateABIInfo(*this)`.
- Data relocation directives include `.gpword`, `.gpdword`, `.dtprelword`, `.dtpreldword`, `.tprelword`, and `.tpreldword`.
- Section aliases/directives include `.rdata`, `.sbss`, and `.sdata`, mapped to ELF sections with MIPS-specific flags where needed.
- `LLVMInitializeMipsAsmParser()` registers `MipsAsmParser` for big/little-endian 32/64-bit MIPS targets.
- Generated matcher support is included via `MipsGenAsmMatcher.inc`; `mnemonicIsValid()` checks mnemonic presence in the generated match table.

Key dependencies visible in the chunk:
- LLVM MC parser/streamer types: `MCAsmParser`, `AsmLexer`, `AsmToken`, `MCExpr`, `MCSymbolRefExpr`, `MCSymbol`, `MCSection`.
- MIPS target state and features: `Mips::Feature*`, `MipsABIFlagsSection::FpABIKind`, ABI predicates such as `isABI_O32()`, `isABI_N32()`, `isABI_N64()`.
- Target streamer interface: many `emitDirective*`, `emitFrame`, `emitMask`, `emitFMask`, relocation-value emission helpers, ABI update hooks, and module-directive gating.
- ELF constants: `ELF::SHT_PROGBITS`, `ELF::SHT_NOBITS`, `ELF::SHF_ALLOC`, `ELF::SHF_WRITE`, `ELF::SHF_MIPS_GPREL`.

Integration role:
- This code is the bridge between textual MIPS assembly directives and LLVM MC’s target-specific object/assembly emission.
- Parser-side feature mutation affects later instruction parsing and validation.
- Streamer calls preserve directives for assembly output or encode their effects into ELF metadata, relocations, sections, and ABI flags.
- Generated instruction matcher integration ties directive-controlled feature bits to mnemonic/instruction availability.

Risks and edge cases:
- Return-value conventions are subtle: many parse helpers return `false` after reporting errors because `ParseDirective()` treats recognized directives as handled.
- Some paths consume `EndOfStatement`; others only validate it. This can be fragile when adding new directives.
- PIC state is duplicated: the comment notes `IsPicEnabled` is tracked in both `MipsTargetELFStreamer` and `MipsAsmParser`.
- ABI restrictions are enforced in several places, e.g. `.module nooddspreg` requires O32, `fp=xx` and `fp=32` require O32, and `.cplocal` requires N32/N64.
- ISA-mode conflicts are explicitly guarded for MIPS64R6 with microMIPS.
- `.cprestore` accepts only absolute stack offsets and treats negative offsets as a warning/no-effect case.
- `.module` directives are only allowed before code unless the internal reallow directive resets the streamer gate.

Study notes:
- For directive work, trace both parser state changes and target streamer emission; both are part of behavior.
- Feature changes come in two forms: local assembler options via `setFeatureBits`/`clearFeatureBits`, and module-level ABI metadata via `setModuleFeatureBits`/`clearModuleFeatureBits`.
- Error handling intentionally mirrors GNU assembler compatibility in places, such as accepting `.ent foo,2` while discouraging it through diagnostics.
- The generated matcher include means many instruction-level details are not visible here; this chunk mainly controls directive parsing and feature availability.
