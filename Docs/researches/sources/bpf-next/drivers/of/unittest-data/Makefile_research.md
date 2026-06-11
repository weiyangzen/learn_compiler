# Research: sources/bpf-next/drivers/of/unittest-data/Makefile

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/unittest-data/Makefile`
- Purpose: build rules for DT overlay/unittest fixture blobs and build-time static overlay validation.
- Important symbols/config: `obj-y += testcases.dtbo.o`; many overlay objects under `CONFIG_OF_OVERLAY`; `DTC_FLAGS_* += -@` to emit `__symbols__`; warning suppressions for intentionally malformed tests; `static_test_{1,2}-dtbs` plus `fdtoverlay`-driven build-time application.
- Dependencies/integration: feeds KUnit/unittest overlay coverage by compiling known-good and intentionally bad `.dtbo` artifacts; static tests verify a subset of overlays can apply at build time even if runtime unittest is not executed.
- Risks/study notes: explicitly excludes known-bad overlays from static apply lists so kernel builds do not fail; warning suppressions indicate some fixture DTS files intentionally violate normal DT checks.
