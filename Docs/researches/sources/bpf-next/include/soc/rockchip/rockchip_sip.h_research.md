# Research: sources/bpf-next/include/soc/rockchip/rockchip_sip.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/rockchip/rockchip_sip.h`
- Purpose: SMCCC/Rockchip SIP call IDs and subcommands for suspend and DRAM-frequency management.
- Important symbols: `ROCKCHIP_SIP_SUSPEND_MODE`, `ROCKCHIP_SIP_DRAM_FREQ`, and the `ROCKCHIP_SIP_CONFIG_DRAM_*` selector constants.
- Dependencies: none.
- Integration role: lets kernel code build SMC calls into Rockchip firmware for suspend/DRAM operations.
- Risks: these are firmware ABI numbers; incorrect usage is not type-safe and can cause hard-to-debug firmware interaction failures.
- Study notes: no wrapper APIs here, only constants. Real semantics live in the call sites and firmware contract.
