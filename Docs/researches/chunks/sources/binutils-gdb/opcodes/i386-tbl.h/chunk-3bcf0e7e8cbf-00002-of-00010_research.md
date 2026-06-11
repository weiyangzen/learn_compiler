## `sources/binutils-gdb/opcodes/i386-tbl.h`

This chunk is a dense slice of the i386 opcode descriptor table. It appears to be a large static array of instruction records, each starting with a mnemonic token like `MN_seto`, `MN_cmovo`, `MN_fld`, `MN_rex64`, plus opcode bytes, operand-count-like integers, an opcode-space selector such as `SPACE_BASE`, `SPACE_0F`, `SPACE_MAP4`, `SPACE_MAP7`, and then several fixed-width numeric subarrays. From the visible content, this file is encoding-level data rather than logic: it enumerates how many x86-family instructions, aliases, prefixes, and map-specific variants are represented for later consumers.

Important visible symbol families:
- `MN_set*` / `MN_setzu*`: condition-code byte-setting forms, including many aliases (`setb`/`setc`, `sete`/`setz`, etc.) and `SPACE_MAP4` variants.
- `MN_cmov*`, `MN_cfcmov*`, `MN_fcmov*`: integer conditional moves, map-4 conditional forms, and x87 conditional moves.
- String/port ops: `MN_cmps`, `MN_scmp`, `MN_ins`, `MN_outs`, `MN_lods`, `MN_movs`, `MN_scas`, `MN_stos`, `MN_xlat`.
- Bit/scan ops: `MN_bsf`, `MN_bsr`, `MN_bt`, `MN_btc`, `MN_btr`, `MN_bts`.
- System/privileged ops: `MN_cpuid`, `MN_rdmsr`, `MN_wrmsr`, `MN_rdtsc`, `MN_sysenter`, `MN_sysexit`, `MN_invlpg`, `MN_lgdt`, `MN_lidt`, `MN_lldt`, `MN_ltr`, `MN_smsw`, `MN_lmsw`, `MN_verr`, `MN_verw`, `MN_hlt`, `MN_invd`, `MN_wbinvd`.
- Prefix/pseudo tokens: `MN_addr16`, `MN_data32`, `MN_lock`, `MN_rep`, `MN_repnz`, segment overrides (`MN_cs`, `MN_fs`, etc.), many `MN_rex*` forms, and synthetic prefix markers like `MN__vex_`, `MN__evex_`, `MN__disp8_`, `MN__load_`, `MN__store_`, `MN__nf_`.
- x87 block: load/store (`MN_fld`, `MN_fstp`, `MN_fild`, `MN_fbld`), arithmetic (`MN_fadd`, `MN_fsub`, `MN_fmul`, `MN_fdiv` and reverse/pop variants), comparisons (`MN_fcom*`, `MN_fucom*`, `MN_fcomi*`), state/control (`MN_finit`, `MN_fldcw`, `MN_fstsw`, `MN_fsave`, `MN_frstor`), and transcendental ops (`MN_fsin`, `MN_fcos`, `MN_fsqrt`, `MN_fyl2x`, etc.).

Configuration/encoding observations from the visible records:
- The first fields are highly regular and likely positional struct members; the final `None`/small integer field often changes with grouped opcodes, suggesting an opcode extension or selector slot.
- `SPACE_*` values clearly partition instruction maps; `SPACE_MAP4` is heavily used for alternative encodings beyond classic `SPACE_0F`.
- Many instructions are duplicated with the same mnemonic/opcode but different operand-count-like field or different numeric subarrays, implying alias spellings, operand-form variants, or mode/prefix-sensitive encodings.
- The nested numeric arrays are opaque in isolation, but patterns suggest they encode operand kinds, ISA/CPU restrictions, side effects, and/or assembler/disassembler flags. Their meaning depends on definitions outside this chunk.

Integration role:
- This table is likely consumed by opcode matching, assembly parsing, instruction emission, and disassembly formatting code elsewhere in the opcodes/binutils stack.
- Prefix pseudo-entries (`MN_rex*`, `MN__vex_`, `MN_lock`, `MN_rep*`, segment overrides) indicate the table is not just “instructions” but part of the front-end encoding grammar.
- The presence of privileged/system ops, undefined-instruction mnemonics (`MN_ud0`, `MN_ud1`, `MN_ud2`, `MN_udb`), and many x87 details suggests this header is a central ABI/tooling artifact for full x86 ISA coverage.

Risks in this slice:
- The data is extremely positional and not self-describing; a single misplaced integer can silently corrupt matching or decoding.
- Alias-heavy regions (`set*`, `cmov*`, `fcmov*`) are easy to desynchronize if one variant is edited without updating related rows.
- Prefix entries reuse actual opcode bytes like `0x66`, `0x67`, `0xf2`, `0xf3`, and `0x40`-`0x4f`; consumers must distinguish semantic prefixes from standalone instructions strictly by table metadata.
- x87 entries mix memory forms, stack-register forms, and implicit-pop variants; incorrect flags here would likely cause subtle assembler/disassembler mismatches.

Study notes:
- Read this chunk as a declarative ISA database, not executable code.
- The clearest way to navigate it is by mnemonic families: `setcc`, string ops, bit ops, system ops, x87, prefixes, then `cmov`/`fcmov`.
- For deeper understanding, the missing struct/enum definitions for the fixed arrays are the key dependency; without those, the mnemonic/opcode/map columns are the most reliable anchors.
- The `SPACE_MAP4` conditional-move/setcc sections and the synthetic prefix entries are especially important if researching modern x86 encoding-map handling.
