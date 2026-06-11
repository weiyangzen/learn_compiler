# Research: sources/bpf-next/drivers/accel/ethosu/ethosu_gem.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/ethosu/ethosu_gem.c`
- Purpose: Ethos-U GEM DMA object management plus command-stream BO creation and software validation/parsing of NPU command buffers.
- Key symbols/config: GEM funcs, `ethosu_gem_create_with_handle()`, `ethosu_validated_cmdstream_info`, command-state parser helpers (`cmd_state_init`, `cmd_to_addr`, `dma_length`, `feat_matrix_length`, `calc_sizes*`), and `ethosu_gem_cmdstream_copy_and_validate()`.
- Dependencies/integration: validated cmdstream metadata is later consumed by job submission to verify region BO sizes and set implicit dependency direction.
- Risks/study notes: validator is security-critical because it derives max region accesses from untrusted command words; several cases are explicitly TODO or architecture-switched (`NPU_OP_RESIZE` warns only); correctness of U65/U85 opcode alias handling deserves close review.
