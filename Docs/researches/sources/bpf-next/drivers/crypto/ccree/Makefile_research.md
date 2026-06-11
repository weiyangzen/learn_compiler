# Research: sources/bpf-next/drivers/crypto/ccree/Makefile

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccree/Makefile`
- Purpose: build manifest for the unrelated `ccree` crypto driver, selecting object composition based on Kconfig.
- Important symbols/configuration: `obj-$(CONFIG_CRYPTO_DEV_CCREE) := ccree.o`; base objects are `cc_driver.o cc_buffer_mgr.o cc_request_mgr.o cc_cipher.o cc_hash.o cc_aead.o cc_sram_mgr.o`; optional objects are gated by `CONFIG_CRYPTO_FIPS`, `CONFIG_DEBUG_FS`, and `CONFIG_PM`.
- Dependencies/integration: standard kernel kbuild aggregation; no code logic here, but it defines feature-dependent link composition.
- Risks: none beyond normal Kconfig/build coupling.
- Study notes: included in this work item but separate from the AMD CCP/PSP code; useful only for build-scope awareness.
