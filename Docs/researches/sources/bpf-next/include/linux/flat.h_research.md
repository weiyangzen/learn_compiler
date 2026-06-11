# Research: sources/bpf-next/include/linux/flat.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/flat.h`
- Purpose: definitions for uClinux flat-format executables, including current and legacy relocation formats.
- Important symbols/config:
  - `struct flat_hdr` with all header fields in network byte order.
  - Format/version macros `FLAT_VERSION`, `OLD_FLAT_VERSION`.
  - Flag bits `FLAT_FLAG_*`.
  - Legacy relocation union `flat_v2_reloc_t` with endian-sensitive bitfields.
- Dependencies: endian-aware integer types such as `__be32`.
- Integration role: ABI description consumed by binary loader/tooling for flat executables.
- Risks: network byte order and legacy bitfield layout make host-endian assumptions dangerous; the `#error` on unknown bitfield order shows this is architecture-sensitive.
- Study notes: comments explicitly freeze old-format evolution; newer users should prefer the v4-style header.
