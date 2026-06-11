# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2xxx_interconnect_data.c

Source group: `group-000704-b6b8cd4d96cd`
Grouped report: `Docs/researches/groups/group-000704-b6b8cd4d96cd_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2xxx_interconnect_data.c`
- Purpose: common OMAP2xxx OCP interconnect definitions linking generic IP blocks and buses.
- Important symbols: exported `struct omap_hwmod_ocp_if` records such as `omap2xxx_l3_main__l4_core`, `omap2xxx_mpu__l3_main`, `omap2_l4_core__uart{1,2,3}`, timer links, DSS links, RNG/SHAM/AES links.
- Dependencies: shared bus/IP instances from `l3_2xxx.h`, `l4_2xxx.h`, `omap_hwmod_common_data.h`, plus firewall constants.
- Integration role: SoC-specific init files append these common links into their manifest arrays, so the hwmod core sees one connected topology instead of isolated module records.
- Risks: several links carry firewall metadata or `OCPIF_SWSUP_IDLE`; those flags are not passive documentation, they affect clock-idle handling in the core. A wrong `user` mask would also distort sleep-dependency management.
- Study notes: link direction matters. Most records model initiator/master to target/slave, but some higher-level behavior in `omap_hwmod.c` only cares about slave-side registration and MPU reachability.
