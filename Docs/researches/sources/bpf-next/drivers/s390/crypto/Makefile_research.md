# Research: sources/bpf-next/drivers/s390/crypto/Makefile

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/Makefile`
- Purpose: build wiring for s390 crypto/AP-related modules.
- Important symbols/configuration: `obj-$(CONFIG_AP)` builds `ap.o`; `obj-$(CONFIG_ZCRYPT)` builds `zcrypt.o` and `zcrypt_cex4.o`; `obj-$(CONFIG_PKEY*)` splits the protected-key framework into base/API plus handler modules; `obj-$(CONFIG_VFIO_AP)` builds `vfio_ap.o`.
- Dependencies: Kconfig options decide which subsystems become built-in or modular.
- Integration role: shows that `pkey_base.o`, `pkey_api.o`, and `pkey_sysfs.o` form the core `pkey` module, while `pkey-cca`, `pkey-ep11`, `pkey-pckmo`, `pkey-uv` are pluggable handlers.
- Risks: module factoring matters for runtime autoload and symbol availability, especially for `pkey_handler_request_modules`.
- Study notes: this file explains the module boundaries far more clearly than the C files alone.
