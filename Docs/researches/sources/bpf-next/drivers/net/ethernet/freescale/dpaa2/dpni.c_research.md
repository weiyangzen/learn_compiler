# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpni.c

Source group: `group-002451-64da622d4a9e`
Grouped report: `Docs/researches/groups/group-002451-64da622d4a9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpni.c`
- Purpose: MC client implementation for DPNI objects, covering link control, pools, queues, buffer layout, offloads, VLAN/MAC filters, hashing/flow steering/QoS, congestion, statistics, and PTP single-step configuration.
- Important symbols/configuration: `dpni_prepare_key_cfg()` converts a generic `dpkg_profile_cfg` into the MC-specific 256-byte extract table; the rest of the file is a large family of typed wrappers around `mc_send_command()`, each encoding a specific `dpni-cmd.h` structure.
- Dependencies: `dpni.h`, `dpni-cmd.h`, `linux/fsl/mc.h`, and generic endian/MC helpers. It also depends conceptually on `dpkg.h` because key extraction rules originate there.
- Integration role: this file is the software boundary between Linux DPAA2 drivers and MC firmware for DPNI network-interface objects. The switch/XSK code in this work item consumes several of these APIs directly (`dpni_set_pools()`, stats, link state, queue setup, etc.).
- Risks/study notes: `dpni_prepare_key_cfg()` assumes the caller provided zeroed 256-byte DMA-able memory, so stale bytes are the caller’s problem; MAC addresses are manually reversed byte-by-byte on set/get, which is a recurring serialization convention to watch; `dpni_set_single_step_cfg()` writes offset/peer-delay/flags but does not visibly program `ptp_onestep_reg_base`, even though the public struct and getter expose it.
