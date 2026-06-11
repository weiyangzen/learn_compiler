# Research: sources/bpf-next/include/acpi/acpi.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acpi.h`
- Purpose: master public ACPICA include that assembles the stable interface surface in a required include order.
- Important symbols: no new types/functions; the value is the ordered inclusion of `platform/acenv.h`, `acnames.h`, `actypes.h`, `acexcep.h`, `actbl.h`, `acrestyp.h`, `platform/acenvex.h`, `acoutput.h`, `acpiosxf.h`, and `acpixf.h`.
- Dependencies/integration: this is the umbrella header for external consumers of ACPICA; order matters because later headers depend on types/macros from earlier ones.
- Risks/study notes: any reorder can silently break macro/type availability; this header is the cleanest entry point for studying ACPICA’s public API layering.
