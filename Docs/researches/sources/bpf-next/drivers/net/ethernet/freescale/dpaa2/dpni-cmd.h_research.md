# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpni-cmd.h

Source group: `group-002451-64da622d4a9e`
Grouped report: `Docs/researches/groups/group-002451-64da622d4a9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpni-cmd.h`
- Purpose: MC wire-format definitions for DPNI control commands, responses, and DMA extension payloads.
- Important symbols/configuration: versioning macros (`DPNI_VER_MAJOR/MINOR`, `DPNI_CMD_V2/V3`), the large `DPNI_CMDID_*` namespace, bitfield helpers (`dpni_set_field`, `dpni_get_field`), queue/pool/IRQ/buffer-layout structs, and the DMA key-layout structs (`dpni_dist_extract`, `dpni_ext_set_rx_tc_dist`).
- Dependencies: `dpni.h` for public enums/limits and generic MC infrastructure for actual command transport.
- Integration role: `dpni.c` serializes all higher-level DPNI operations into these exact layouts; `dpni_prepare_key_cfg()` specifically targets `struct dpni_ext_set_rx_tc_dist`.
- Risks/study notes: this header is the most ABI-dense item in the set. Many commands are versioned individually, so compatibility bugs can come from choosing the wrong command ID even if the public API shape is unchanged.
