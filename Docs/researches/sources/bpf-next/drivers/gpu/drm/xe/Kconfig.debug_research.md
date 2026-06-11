# Research: sources/bpf-next/drivers/gpu/drm/xe/Kconfig.debug

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/Kconfig.debug`
- Purpose: debug/developer-focused Kconfig controls for xe warnings, runtime debugging, SR-IOV diagnostics, memirq/memory debug, KUnit tests, GuC debug, and userptr invalidation fault injection.
- Important symbols/configuration: `DRM_XE_WERROR`, `DRM_XE_DEBUG`, `DRM_XE_DEBUG_VM`, `DRM_XE_DEBUG_SRIOV`, `DRM_XE_DEBUG_MEMIRQ`, `DRM_XE_DEBUG_MEM`, `DRM_XE_KUNIT_TEST`, `DRM_XE_DEBUG_GUC`, `DRM_XE_USERPTR_INVAL_INJECT`.
- Dependencies/integration: mostly guarded by `EXPERT`, `!COMPILE_TEST`, `DEBUG_FS`, `KUNIT`, or `DRM_GPUSVM`; these flags shape build flags and optional test/debug objects in the Makefile.
- Risks/study notes: indentation is mixed but syntactically Kconfig-style. Several options are intentionally hidden from broad configs to avoid breaking CI or enabling expensive debug behavior by default.
