## `sources/binutils-gdb/gas/config/kvx-parse.h`

This chunk is a table-heavy, `kv3_v2`-specific slice of the KVX GAS parser definition. Its visible role is to bind lexical classes and parser steering tables to one ISA revision: register/modifier/immediate/instruction/separator classes are assembled into `token_classes_kv3_v2`, then a large family of `rule_kv3_v2_xxxx` arrays encodes parser transitions for the same target.

Important visible symbols:
- `mod_classes_kv3_v2`, `imm_classes_kv3_v2`, `insn_classes_kv3_v2`, `sep_classes_kv3_v2`: `struct token_class` arrays terminated by `{ NULL, -1, -1 }`.
- `imm_classes_kv3_v2` encodes immediate forms by enum plus width/sign convention, e.g. `Immediate_kv3_v2_unsigned6`, `Immediate_kv3_v2_signed10`, `Immediate_kv3_v2_pcrel27`; negative sizes appear to mark signed forms.
- `insn_classes_kv3_v2` is the dominant payload: hundreds of mnemonics (`add*`, `fadd*`, `mul*`, `ld/st*`, cache/TLB ops, vector/x* ops, etc.) map token arrays like `insn_kv3_v2_addd` to enum IDs like `Instruction_kv3_v2_addd`, with `arr_len(...)` carrying token count.
- `token_classes_kv3_v2` aggregates all class tables for downstream parser use.
- `rule_kv3_v2_0000` onward are `struct steering_rule` arrays with fields `.steering`, `.jump_target`, `.stack_it`; `-1` is clearly an end/sentinel marker, while `-2`/`-3` are special control values used in a few rules.

Dependencies visible in the chunk:
- Data structure and macro dependencies: `struct token_class`, `struct token_classes`, `struct steering_rule`, `arr_len`.
- Symbol dependencies defined elsewhere in the file or earlier includes: token arrays (`insn_kv3_v2_*`, `pmd_kv3_v2_*`, `sep_kv3_v2_*`), enum/constants (`Instruction_kv3_v2_*`, `Immediate_kv3_v2_*`, `Separator_kv3_v2_*`).
- Integration dependency: the rule tables depend on stable numeric steering IDs; many rules cross-reference other rule numbers via `jump_target` and `stack_it`.

Integration role:
- This is effectively declarative parser data for the KVX `kv3_v2` assembler frontend.
- The token class tables define what the lexer/parser can recognize for this ISA variant.
- The steering-rule tables define how recognized tokens drive parse-state transitions, so they sit directly on the syntax-to-instruction-selection path that affects accepted assembly syntax and emitted encodings.

Risks and maintenance concerns:
- The file is extremely brittle to manual edits: enum IDs, token arrays, and rule indices must stay perfectly aligned.
- The immediate table embeds semantic width/sign data in raw integers; changing conventions would silently break validation/parsing.
- The steering tables use opaque numeric cross-links (`992`, `1706`, etc.); debugging parser behavior from this layer alone is difficult.
- The repetitive, regular structure strongly suggests generated output; hand-editing generated sections risks divergence from the source generator.
- Large static tables increase compile-time/data footprint and make review-by-diff noisy.

Study notes:
- Start from `token_classes_kv3_v2` as the entry point, then trace one mnemonic from `insn_classes_kv3_v2` into the corresponding `rule_kv3_v2_*` references.
- Treat `rule_kv3_v2_0000` as a dispatch/root table: unlike the many singleton rules, it fans out across most steering IDs.
- Pay special attention to the few nontrivial rules (`0015`, `0016`, `0019`, `0021`, `0022`, `0028`, `0030`, `0034`, `0038`, `0039`, `0789`-`0826`), since they expose actual grammar sharing/stacking behavior rather than simple terminal acceptance.
- Because this is only a partial chunk, the concrete meaning of steering IDs and special negative control values is not visible here.
