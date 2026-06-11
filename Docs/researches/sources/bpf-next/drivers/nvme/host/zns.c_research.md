# Research: sources/bpf-next/drivers/nvme/host/zns.c

Source group: `group-002935-cd2c4fc43036`
Grouped report: `Docs/researches/groups/group-002935-cd2c4fc43036_research.md`

## `sources/bpf-next/drivers/nvme/host/zns.c`
- Purpose: Host-side Zoned Namespace support: identify/query zoned capabilities, report zones, propagate limits to blk queue limits, and build zone-management commands.
- Important symbols/configuration:
  - `nvme_set_max_append` reads ZNS controller identify data and derives `ctrl->max_zone_append`.
  - `nvme_query_zone_info` checks zone append support, enforces read-only fallback when unsupported, reads namespace ZNS identify data, and fills `nvme_zone_info`.
  - `nvme_update_zone_info` maps ZNS info into `queue_limits`.
  - `nvme_ns_report_zones` allocates a report buffer, issues repeated `zone_mgmt_recv` commands, and converts descriptors to block-layer `blk_zone` reports.
  - `nvme_setup_zone_mgmt_send` fills a zone management send command, including `RESET ALL`.
- Dependencies:
  - NVMe admin/I/O sync command submission.
  - Block zoned-device APIs (`queue_limits`, `blk_report_zones_args`, `disk_report_zone`).
  - ZNS identify/report structures from NVMe headers.
- Integration role:
  - Bridges NVMe ZNS protocol data to Linux block zoned-device abstractions.
  - Used when a namespace advertises `NVME_CSI_ZNS`; updates namespace flags and queue capabilities visible to upper layers.
- Risks / tricky areas:
  - The driver rejects non-power-of-two zone sizes and nonzero `zoc`; unsupported device capabilities hard-fail namespace setup.
  - `nvme_ns_report_zones` bounds the report buffer by queue limits and retries by advancing `sector`; correctness depends on descriptor count and capacity math.
  - Read-only forcing on missing zone append support is policy embedded here, not merely reporting.
- Study notes:
  - The file is narrow: it handles capability discovery/reporting, not actual zone write/append fast paths.
  - `nvme_zns_alloc_report_buffer` is worth reading for how the host chooses a transfer size that satisfies hardware and segment limits.
