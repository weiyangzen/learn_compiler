# Research: sources/bpf-next/drivers/memory/stm32_omm.c

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/stm32_omm.c`
Purpose: STM32MP25 Octo Memory Manager driver. It coordinates two OSPI child instances, programs OMM mux/CS override behavior, validates/sets AMCR memory-map partitioning, and populates child devices.

Important symbols/configuration:
- `struct stm32_omm` holds OMM register base, memory-map resource, bulk clocks, child resets, saved control register, and a `restore_omm` flag for resume.
- `stm32_omm_set_amcr()` cross-checks DT `memory-region` entries against the OMM memory-map aperture and a syscfg AMCR field; it can program or only verify the AMCR split.
- `stm32_omm_configure()` disables child OSPIs first, gathers child clock rates, resets the OMM block, then applies optional DT properties `st,omm-mux`, `st,omm-req2ack-ns`, and `st,omm-cssel-ovr`.
- Firewall/resource access is checked for the OMM itself and each child via `stm32_firewall_*`.

Dependencies/integration:
- Depends on runtime PM, bulk clocks (`omm`, `ospi1`, `ospi2`), exclusive child resets, syscfg regmap phandle args (`st,syscfg-amcr`), child platform population, and STM32 firewall APIs.
- Child count is fixed at exactly two.

Risks:
- `stm32_omm_set_amcr()`’s `res1` overlap check relies on prior loop state and only compares the second region against the first; the code assumes exactly two children.
- When muxing is enabled, child clocks must stay enabled persistently; suspend/resume and remove must mirror that correctly.
- Access-denied mode still verifies AMCR coherence but cannot fix it, so broken firmware/syscfg state becomes fatal.

Study notes:
- This driver is more of a topology/orchestration layer than a memory protocol driver.
- The key model is: validate memory-map partitioning, possibly rewire OMM, then create two OSPI children.
