# Research: sources/bpf-next/scripts/asn1_compiler.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/asn1_compiler.c`
- Purpose: host utility that tokenizes a simplified ASN.1 grammar, parses type definitions, and emits a C bytecode/state-machine decoder plus header declarations.
- Important symbols: token/directive tables (`enum token_type`, `directives[]`, `token_to_tag[]`), parse structures (`struct token`, `struct type`, `struct element`, `struct action`), front-end stages `tokenise()`, `build_type_list()`, `parse()`, and back-end `render()`.
- Dependencies/integration: consumes grammar input file and produces `<grammar>.asn1.c` / `.h` using Linux ASN.1 BER bytecode opcodes from `linux/asn1_ber_bytecode.h`. Generated output exposes `const struct asn1_decoder <grammar>_decoder`.
- Risks/study notes: parser intentionally supports only a subset of ASN.1; `SET` is explicitly unsupported at render time and exits. It uses token-array allocation proportional to half the input size and many `exit(1)` parse failures, so it is tooling, not a library. Good study path: tokenization -> type index via `bsearch` -> recursive `parse_type()` -> two-pass bytecode layout.
