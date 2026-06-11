## `sources/binutils-gdb/opcodes/arc-tbl.h`

This chunk is a declarative opcode-table slice for ARC instructions, not executable logic. Each row maps a mnemonic plus operand form to a fixed encoding/mask pair, architecture gates, instruction-class tags, operand descriptors, and optional suffix/condition flags. The visible range is dominated by ARCv2 DSP/MPY vector-style instructions (`vadd*`, `vsub*`, `vmac*`, `vmpy*`, `vpack*`, `vperm`, shifts/extracts), with a few kernel/control entries (`wevt`, `wlfc`) and generic ALU ops (`xbfu`, `xor`, `xor_s`, `xpkqb`).

Important visible symbols/configuration:
- Architecture/feature gating: `ARC_OPCODE_ARCv2EM`, `ARC_OPCODE_ARCv2HS`, `ARC_OPCODE_ARC600`, `ARC_OPCODE_ARC700`.
- Functional buckets: `DSP`, `MPY`, `KERNEL`, `ARITH`, `LOGICAL`; subfeature tags like `MPY7E`, `MPY8E`, `MPY9E`, `SHFT2`, `NONE`.
- Operand descriptors: register classes such as `RA_CHK`, `RB_CHK`, `RAD`, `RBD`, `RC`, duplicated-register constraints like `RBdup`, `RBDdup`, immediates `UIMM6_20`, `SIMM12_20`, `LIMM`, `LIMMdup`, and zero-register `ZA`.
- Suffix/qualifier flags: `C_CC` for condition-code forms and `C_F` for `.f` flag-setting forms.
- Comments encode the assembly syntax and exact bit layout; the initializer immediately below is the machine-readable version.

Dependencies and integration role:
- This header clearly depends on struct/enum/macro definitions elsewhere in `opcodes` for operand kinds, CPU masks, extension classes, and suffix flags.
- The table is likely consumed by ARC assembler/disassembler codegen/matching paths: assembler-side instruction lookup/validation, disassembler mnemonic selection, and feature gating by selected CPU/extensions.
- The repeated variants per mnemonic show how one logical instruction fans out across operand forms: register/register/register, zero-destination forms, small immediates (`u6`, `s12`), long immediates (`limm`), and conditional forms.

Risks visible in this chunk:
- The file is heavily hand-maintained and repetition-heavy, so copy/paste drift is a real risk: comments, masks, operand descriptors, and feature tags must stay aligned.
- Some mnemonics/encodings intentionally appear multiple times with different feature buckets, notably `vmpy2h`/`vmpy2hu`, where the same encoding is exposed both as DSP and as MPY-extension-gated forms on `ARC_OPCODE_ARCv2HS`; downstream matching order matters.
- Operand-constraint correctness is subtle: `RBdup`/`RBDdup`, `LIMMdup`, and `ZA` encode semantic restrictions that are easy to break if entries are edited mechanically.
- A few visible rows are worth double-checking during study because they look especially copy-paste-prone, for example nearby `vasl2h`/`vasls2h` families where comments/encodings are extremely similar.

Study notes:
- Read each row as: `mnemonic`, `opcode bits`, `mask`, `allowed CPUs`, `major class`, `subfeature`, `operands`, `suffixes`.
- The table is patterned by instruction family; once one family is understood, the rest are template expansions over operand forms.
- For ABI/binary-tooling work, the key data here are the opcode/mask pairs plus CPU/extension guards; those determine exact encoding acceptance and disassembly rendering.
