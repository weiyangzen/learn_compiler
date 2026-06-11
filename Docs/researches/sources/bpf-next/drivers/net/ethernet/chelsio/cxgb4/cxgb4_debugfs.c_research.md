# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_debugfs.c

Source group: `group-002433-56f563b3ce8a`
Grouped report: `Docs/researches/groups/group-002433-56f563b3ce8a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_debugfs.c`
- Purpose: very large debugfs surface for cxgb4, exposing hardware traces, queues, registers, memory, firmware logs, DCB state, RSS state, sensors, stats, flash contents, and writable control knobs.
- Important symbols/configuration:
  - `seq_tab` helpers (`seq_open_tab`, `seq_tab_trim`, `seq_tab_ops`) provide the reusable table-backed `seq_file` pattern used throughout.
  - `*_show` / `*_open` pairs implement debugfs files for CIM/TP/ULP logic analyzers, mailbox logs, MPS trace filters, TCAM, RSS tables/config, DCB info, queue info, memory windows, TID usage, stats, etc.
  - `t4_setup_debugfs()`: registers the debugfs tree and conditionally adds chip-specific files and raw memory regions.
  - `CONFIG_CHELSIO_T4_DCB` gates `dcb_info`; `CONFIG_IPV6` gates `clip_tbl`; crypto/TLS/IPsec config gates some stats output.
- Dependencies:
  - Broadest dependency fan-out in this subset: core driver types plus `t4_*` register/firmware helpers, CUDBG memory helpers, L2T, TC mqprio, DCB state, and Linux debugfs/seq_file APIs.
  - Uses direct MMIO reads/writes, firmware mailbox commands, and adapter locks like `win0_lock`, `stats_lock`, `uld_mutex`, `vi_mirror_mutex`.
- Integration role:
  - Operational/forensics interface for developers and support, not data path logic.
  - Bridges cached driver state and direct hardware snapshots into human-readable inspection files.
  - Some writable nodes actively reconfigure hardware or inject mailbox/trace settings.
- Risks:
  - Several nodes provide powerful raw access (`mbox*` write, memory/flash readers, trace filter writes); safety relies on debugfs permissions and operator discipline.
  - `devlog_show()` does `seq_printf(seq, e->fmt, ...)` based on firmware-provided format strings; the comment explicitly notes dependency on firmware using kernel-compatible formats.
  - Many readers walk live structures without full serialization, especially mailbox logging; output may be inconsistent by design.
  - This file mixes chip-generation branching extensively (`is_t4/is_t5/is_t6`), so decoding paths are hardware-version sensitive.
- Study notes:
  - Start with `t4_setup_debugfs()` to inventory the surface area.
  - Then read `seq_open_tab()`/`seq_tab_show()` to understand the common pattern used by most dump files.
  - `sge_qinfo_show()` and `mps_trc_write()` are the densest logic: one maps many queue families into a linear seq view, the other parses a mini command language into trace filter programming.
