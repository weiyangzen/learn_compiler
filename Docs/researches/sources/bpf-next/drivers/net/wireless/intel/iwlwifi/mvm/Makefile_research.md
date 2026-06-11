# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/Makefile

Source group: `group-002814-a17570126fff`
Grouped report: `Docs/researches/groups/group-002814-a17570126fff_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/Makefile`
- Purpose: build manifest for the legacy/new MVM driver object and optional subcomponents.
- Important symbols/config: `obj-$(CONFIG_IWLMVM) += iwlmvm.o`; `obj-$(CONFIG_IWLWIFI_KUNIT_TESTS) += tests/`; feature-gated objects for debugfs, LEDs, suspend (`d3.o`), and MEI vendor commands.
- Dependencies: kernel Kbuild config symbols drive inclusion; `subdir-ccflags-y += -I $(src)/../` shares parent include paths.
- Integration role: shows module composition and confirms that files like `binding.c`, `coex.c`, `d3.c`, `debugfs*.c` are all compiled into `iwlmvm.o`.
- Study notes: useful map for locating adjacent logic; MLD support in MVM is split across `mld-*` files rather than replacing classic `tx.o`, `sta.o`, etc.
