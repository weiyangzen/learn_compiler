# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1_vtu.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1_vtu.c`
- Purpose: implements VLAN Translation Unit and Spanning Tree Unit read/write/iterate/flush logic plus VTU violation IRQ handling.
- Important symbols: `mv88e6xxx_g1_vtu_vid_*`, `*_fid_*`, and `*_sid_*` marshal split VTU metadata; `mv88e6185_g1_vtu_data_*()` versus `mv88e6390_g1_vtu_data_*()` capture the major layout difference; `mv88e6xxx_g1_stu_getnext()` and `*_stu_loadpurge()` reuse the VTU op engine.
- Integration: used by higher-level VLAN/STP management and by devlink debug region snapshots; `mv88e6xxx_g1_vtu_flush()` also clears `chip->fid_bitmap`, tying VTU state to ATU/devlink enumeration.
- Risks and study notes: the code mixes common VTU op flow with chipset-specific packing, so wrong helper selection would silently corrupt membership/state data; IRQ handling only reports SPID/VID and does not snapshot full VTU contents.
