# Research: sources/bpf-next/drivers/nvme/common/Makefile

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvme/common/Makefile`
- Purpose: build rules for common NVMe support objects.
- Important symbols/config: `nvme-auth.o` from `auth.o`, `nvme-keyring.o` from `keyring.o`, and `tests/auth_kunit.o` under `CONFIG_NVME_AUTH_KUNIT_TEST`.
- Dependencies/integration: `ccflags-y += -I$(src)` allows local header inclusion across the common subtree.
- Risks/study notes: module/object split mirrors Kconfig: authentication and keyring can be enabled independently.
