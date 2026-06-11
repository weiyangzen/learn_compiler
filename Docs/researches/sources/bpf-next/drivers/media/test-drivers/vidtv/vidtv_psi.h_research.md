# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_psi.h

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_psi.h`
- Purpose: declares PSI constants, fixed PIDs, packed on-wire-ish structs, descriptor/table APIs, and write-argument structs shared by the serializer; important configuration includes `MAX_SECTION_LEN`, `EIT_MAX_SECTION_LEN`, `VIDTV_*_PID`, descriptor IDs, and the ownership/assign APIs for PAT/PMT/SDT/EIT content.
- Risks/study notes: many packed structs contain kernel pointers (`next`, descriptor strings/lists), so these are not direct wire layouts and must only be serialized through the `.c` helpers; section-length comments and helper docs are good anchors for understanding why serializers strip pointers and recompute lengths before emission.
