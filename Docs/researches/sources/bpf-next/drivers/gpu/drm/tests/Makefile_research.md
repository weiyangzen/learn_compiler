# Research: sources/bpf-next/drivers/gpu/drm/tests/Makefile

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/Makefile`
- Purpose: build list for DRM KUnit tests in this directory.
- Important configuration:
  - `CONFIG_DRM_KUNIT_TEST_HELPERS` builds `drm_kunit_helpers.o`.
  - `CONFIG_DRM_KUNIT_TEST` builds a broad suite of helper/core tests.
  - `CFLAGS_drm_mm_test.o := $(DISABLE_STRUCTLEAK_PLUGIN)` applies a per-object compiler override.
- Dependencies: Kconfig symbols and the individual test source files.
- Integration role: wires DRM unit tests into the kernel build; this subset includes generic DRM tests, not Tegra-specific ones.
- Risks: no visible Tegra-targeted tests in this manifest, so Tegra code here depends on generic DRM/host1x coverage elsewhere.
- Study notes: useful as an inventory of currently enabled DRM KUnit coverage.
