# Research: sources/bpf-next/drivers/soundwire/qcom.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/qcom.c`
- Purpose: Qualcomm SoundWire master driver with MMIO/AHB register access, interrupt handling, port allocation/configuration, DAI registration, and runtime PM/clock-stop handling.
- Important symbols/config:
  - Large register/bitfield table abstracts multiple hardware versions; `qcom_swrm_data` selects defaults and register layout via DT compatible.
  - Core transport ops: `qcom_swrm_xfer_msg()`, FIFO wait/read/write helpers, broadcast handling, enumeration/status parsing, and IRQ handlers.
  - Port/stream side: `qcom_swrm_compute_params()`, port programming callbacks, `qcom_swrm_stream_alloc_ports()`, ASoC DAI ops.
  - Probe/runtime PM: `qcom_swrm_probe()`, `qcom_swrm_init()`, `swrm_runtime_suspend()/resume()`.
- Dependencies/integration:
  - Implements generic `sdw_master_ops` and `sdw_master_port_ops`.
  - Consumes DT properties (`qcom,*`), regmap or MMIO, clocks/resets, and SoundWire core master/stream APIs.
- Risks:
  - Complex version branching across v1.3/v1.5/v1.6/v1.7/v2.0/v3.1 layouts.
  - FIFO command matching relies on rolling command IDs and retry/flush behavior; subtle desync bugs are possible.
  - Port allocation uses shared bitmaps and some implicit numbering fallback (`i` growth through slave ports), so mixed topologies deserve scrutiny.
  - Several error paths log and continue after hardware anomalies, especially in IRQ handling.
- Study notes: this is a full non-Intel controller implementation and a good contrast with Intel’s Cadence-backed model. It owns more of the bus protocol directly.
