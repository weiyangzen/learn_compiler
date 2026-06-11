# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/loongarch64/dis-amswap-ud.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/loongarch64/dis-amswap-ud.s`
Purpose: LoongArch disassembler canonicalization test around `ud` vs `amswap.w`. Key symbols/config: labeled blocks `ud` and `amswap_w`; comments describe when `amswap.w rd,$r1,rd` should disassemble as `ud ui5` and when it should not. Integration: tests objdump pretty-print rules, not execution semantics. Risks/study: register equality (`rd == rj`) is the discriminant.
