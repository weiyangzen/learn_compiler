# Research: sources/bpf-next/drivers/tee/optee/Kconfig

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/optee/Kconfig`
- Purpose: Kconfig entries for OP-TEE and selected optional features.
- Important symbols/config: `CONFIG_OPTEE` depends on `HAVE_ARM_SMCCC`, `MMU`, and tolerates RPMB being absent; `OPTEE_INSECURE_LOAD_IMAGE` allows loading BL32 firmware from the filesystem on ARM64 with explicit security warnings; `OPTEE_STATIC_PROTMEM_POOL` is enabled when protected-memory and dma-buf heap prerequisites exist.
- Dependencies: ARM secure monitor calling convention and MMU support.
- Integration role: exposes the main OP-TEE provider and opt-in platform/security variations.
- Risks: `OPTEE_INSECURE_LOAD_IMAGE` is explicitly security-sensitive.
- Study notes: this file signals the two major ABI implementations later initialized in `core.c`: SMC and FFA.
