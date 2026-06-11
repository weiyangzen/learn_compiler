# Research: sources/bpf-next/drivers/acpi/acpica/accommon.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/accommon.h`
- Purpose: canonical “include everything internal” header for ACPICA sources.
- Important symbols/config: ordered includes of `acconfig.h`, `acmacros.h`, `aclocal.h`, `acobject.h`, `acstruct.h`, `acglobal.h`, `achware.h`, `acutils.h`, and optionally `acclib.h`.
- Dependencies: almost every internal ACPICA type and global comes transitively from here.
- Integration role: normalizes internal compile environment and enforces include ordering, which matters because later headers depend on types/macros from earlier ones.
- Risks: broad transitive inclusion increases coupling; changing include order can break opaque type assumptions across the subsystem.
- Study notes: treat this as the root internal header; the rest of the ACPICA headers in this manifest are pieces of the API surface it aggregates.
