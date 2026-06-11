# Research: sources/bpf-next/drivers/nvdimm/Makefile

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/nvdimm/Makefile`
- **Purpose:** Kbuild composition for the libnvdimm subsystem and related drivers.
- **Important symbols/config:** `libnvdimm.o` is assembled from `core.o`, `bus.o`, `dimm_devs.o`, `dimm.o`, `region*.o`, `namespace_devs.o`, `label.o`, `badrange.o`, and feature-conditioned objects like `claim.o`, `pfn_devs.o`, `dax_devs.o`, `security.o`. Standalone outputs include `nd_pmem.o`, `nd_btt.o`, `nd_e820.o`, `of_pmem.o`, `virtio_pmem.o`, `ramdax.o`.
- **Dependencies:** Mirrors the Kconfig symbols in the same directory. Test build pulls `../../tools/testing/nvdimm/test/iomap.o`.
- **Integration role:** Shows which files comprise the core bus library versus transport-specific / personality-specific drivers.
- **Risks:** None in logic; main research value is object composition.
- **Study notes:** `badrange.o` is always part of `libnvdimm.o`, so bad-range tracking is core subsystem behavior, not an optional addon.
