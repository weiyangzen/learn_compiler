# Research: sources/bpf-next/drivers/gpu/drm/Makefile

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/Makefile`
DRM build graph and local compiler policy: it enables optional dynamic-debug CFLAGS, forces a W=1-style warning set, optionally upgrades warnings to errors, enumerates `drm-y` core objects, wires helper libraries (`drm_exec.o`, `drm_gpuvm.o`, `drm_buddy.o`, GEM/TTM/KMS helpers), always descends into `tests/`, and defines the header self-test recipe. Dependencies are pure Kbuild/config integration; the header-test target also invokes `kernel-doc` and double-includes headers to catch missing guards. Integration role is central compilation/link organization for the DRM subtree; risks are local warning policies surfacing issues not seen elsewhere and config-driven object composition affecting ABI/export availability. Study note: this file is the quickest map of which DRM helper library each config option actually builds.
