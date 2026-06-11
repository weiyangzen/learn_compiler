## `sources/llvm-project/llvm/test/MC/AArch64/basic-a64-instructions.s`

Purpose: a broad LLVM MC regression file for AArch64 assembler/disassembler coverage. It feeds `llvm-mc` with `-triple aarch64-none-linux-gnu -show-encoding -mattr=+v8a,+fp-armv8` and uses `FileCheck` to verify accepted syntax, emitted encodings, fixups, and canonical disassembly forms.

Important symbols/configuration:
- `_func` is just an anchor label; the file is effectively a catalog of instruction forms, not executable logic.
- The `RUN:` line fixes architecture features and requires encoding display, so this is testing MC parsing/printing, not codegen.
- `CHECK` lines validate exact bytes, relocation/fixup kinds, and alias behavior such as `cmn/cmp`, `neg/mneg/ngc`, `mov`, `tst`, `cset/csetm`, and preferred spellings for many bitfield and system instructions.
- Comments with `FIXME` document known non-canonical disassembly gaps, which are part of the test’s intent.

Dependencies/integration role:
- Depends on LLVM’s AArch64 MC layer, `llvm-mc`, and `FileCheck`.
- Exercises many assembler subsystems in one place: integer ALU, shifts/extends, immediates, bitfield aliases, branches and fixups, floating-point, load/store addressing modes, exclusive accesses, system instructions, `mrs/msr` system register name tables, and relocation syntax such as `:lo12:` and `#:abs_g*`.
- Also validates ABI/tooling-relevant details: exact opcode bytes, PC-relative fixups, GOT/LO12-style fixups, SP vs ZR register encoding behavior, and accepted system-register spellings.

Risks:
- Extremely dense and multi-purpose; a single MC printer/parser change can fail many unrelated checks and make triage noisy.
- Many checks intentionally allow alternate disassembly spellings via regex; that reduces brittleness but can also mask printer churn.
- Alias-heavy cases and SP/ZR edge cases are easy places for regressions because syntax and encoding semantics differ subtly.
- The long `mrs/msr` blocks are effectively a register-name database regression; they are high value but tedious to maintain when architecture tables evolve.

Study notes:
- Use this file as a reference map of “documented ARM syntax -> LLVM accepted syntax -> emitted bytes/fixup kind”.
- Pay attention to recurring edge patterns: `sp`/`wsp` vs `xzr`/`wzr`, shifted vs extended register forms, immediate range boundaries, post/pre-indexed addressing, and alias/canonicalization expectations.
- The file is especially useful when learning which behaviors live in the assembler/printer rather than later codegen or linker stages.

## `sources/llvm-project/llvm/test/MC/AArch64/basic-pic.s`

Purpose: a focused PIC relocation test for AArch64 ELF objects. It assembles to an object file, dumps relocations with `llvm-objdump -r`, and checks that symbol access patterns produce the expected relocation records.

Important symbols/configuration:
- `RUN:` uses `llvm-mc -filetype=obj` and `llvm-objdump -r`; this is about relocation selection, not instruction bytes.
- Functions under test:
  - `get_globalvar`: GOT-based access to `var`, then load the pointed-to word.
  - `get_globalvaraddr`: GOT-based materialization of `var`’s address.
  - `get_hiddenvar`: direct page+lo12 load of a hidden symbol.
  - `get_hiddenvaraddr`: direct page+lo12 address materialization of a hidden symbol.
  - `get_func`: GOT lookup of a function symbol.
- Data symbols:
  - `var`: global `.bss` object.
  - `hiddenvar`: `.hidden` global `.bss` object.

Dependencies/integration role:
- Depends on AArch64 ELF relocation lowering, PIC syntax operators (`:got:`, `#:got_lo12:`, `#:lo12:`), and objdump’s relocation printer.
- Verifies important integration rules:
  - default-visible globals use GOT relocations: `R_AARCH64_ADR_GOT_PAGE` + `R_AARCH64_LD64_GOT_LO12_NC`;
  - hidden symbols use direct page/lo12 relocations: `R_AARCH64_ADR_PREL_PG_HI21` plus either `R_AARCH64_LDST32_ABS_LO12_NC` or `R_AARCH64_ADD_ABS_LO12_NC`;
  - a function defined in the same file still needs GOT relocations under PIC, and the `adrp` must not be relaxed away.

Risks:
- This test is tightly coupled to ELF relocation naming and AArch64 PIC conventions; backend relocation policy changes will break it immediately.
- The `get_func` case guards against an easy optimizer mistake: treating a locally known function symbol as relaxable when PIC semantics still require GOT indirection.
- Hidden-visibility handling is subtle; using the wrong relocation family would still assemble but change linkage/runtime behavior.

Study notes:
- This file is a compact reference for when AArch64 PIC uses GOT indirection versus direct page-relative access.
- Compare `hiddenvar` and `var`: same basic access shape, different visibility, different relocation classes.
- The pairing of `adrp` with either `ldr/add` plus a specific low-12 relocation is the key pattern to remember.
