# Research: sources/bpf-next/drivers/dax/Kconfig

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/Kconfig`
- Build-time configuration for DAX core plus device-dax, pmem, hmem, CXL, fsdev, and kmem frontends.
- Important symbols/config: `DAX`, `DEV_DAX`, `DEV_DAX_PMEM`, `DEV_DAX_HMEM`, `DEV_DAX_CXL`, `DEV_DAX_FSDEV`, `DEV_DAX_KMEM`; note unusual always-true dependency patterns like `depends on CXL_ACPI || !CXL_ACPI` used to express optional linkability.
- Integration role: defines which DAX backends can bind to memory ranges exported by libnvdimm, HMEM, or CXL region code.
- Risks / study notes: defaults make several DAX modes auto-enable when dependencies exist, so feature interactions matter. `DEV_DAX_CXL` explicitly coordinates with `CXL_REGION`, while `DEV_DAX_HMEM` remains a fallback path for soft-reserved memory.
