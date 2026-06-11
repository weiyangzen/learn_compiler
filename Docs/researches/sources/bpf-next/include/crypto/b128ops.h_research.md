# Research: sources/bpf-next/include/crypto/b128ops.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/b128ops.h`
Purpose: minimal 128-bit big-endian/little-endian block types and XOR helpers. Key symbols/config: `be128`, `le128`, `be128_xor()`, `le128_xor()`. Dependencies/integration: common utility layer for GCM/XTS/GF(2^128) code and other block-mode math. Risks/study notes: the structs encode ordering conventions in field layout, so mixing `be128` and `le128` without conversion is a correctness bug.
