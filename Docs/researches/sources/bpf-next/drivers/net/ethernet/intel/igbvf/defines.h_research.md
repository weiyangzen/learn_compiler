# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/defines.h

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/defines.h`
- Purpose: common VF-specific hardware/software constants for descriptor sizing, queue enable bits, status bits, error codes, and duplex/speed values.
- Important symbols/config: descriptor multiple requirements (`REQ_{TX,RX}_DESCRIPTOR_MULTIPLE`), RX/TX status/error bit masks, `E1000_CTRL_RST`, `E1000_STATUS_*`, `E1000_SRRCTL_*`, queue enable bits, and `E1000_VF_INIT_TIMEOUT`.
- Dependencies/integration role: consumed throughout `netdev.c`, `vf.c`, and `ethtool.c` to interpret descriptor writeback state and program queue/register fields.
- Risks/study notes: this header mixes protocol-facing values (speed/duplex) with hardware bitfields; several macros are used in arithmetic/alignment paths, so wrong values would corrupt ring programming or stats interpretation.
