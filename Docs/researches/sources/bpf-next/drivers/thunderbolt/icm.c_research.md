# Research: sources/bpf-next/drivers/thunderbolt/icm.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/icm.c`
- Purpose: firmware-based connection manager implementation for multiple Intel Thunderbolt/USB4 generations (Falcon Ridge through Maple Ridge/TGL-era systems).
- Important symbols/config:
  - `struct icm` is the per-domain private state: request serialization, delayed rescan work, optional PCIe2CIO access, safe-mode/rpm/protocol capability flags, last USB4 NVM auth result, and generation-specific function table.
  - `icm_request()` is the generic ICM config-channel RPC path, using `tb_cfg_request_sync()` with multi-packet support via `icm_match()`/`icm_copy()`.
  - PCIe-to-CIO mailbox helpers (`pcie2cio_read/write`) support manual firmware bring-up and PHY/link reset on older hardware.
  - Device/XDomain event handlers (`icm_fr_*`, `icm_tr_*`, `icm_icl_*`) map firmware notifications into switch/XDomain object add/update/remove flows.
  - Driver-ready and secure-connect methods differ by generation (`icm_fr_driver_ready`, `icm_ar_driver_ready`, `icm_tr_driver_ready`, approval/key/challenge helpers).
  - USB4 switch proxy ops are implemented by `icm_usb4_switch_op()` and async NVM auth tracking.
  - `icm_probe()` selects `tb_cm_ops` and generation-specific callbacks from PCI IDs.
- Dependencies: `tb_domain_alloc`, `tb_ctl` config messaging, NHI mailbox commands, switch/XDomain alloc/add/remove helpers, PM runtime, PCI config space, crypto/HMAC logic indirectly via `domain.c`.
- Integration role: this is the firmware CM backend plugged into `domain.c`; it owns discovery, authorization, XDomain path approval, suspend/resume rescan, safe mode, boot ACL, and USB4 proxy ops when firmware is authoritative.
- Risks:
  - Event-driven topology repair is complex; stale switch/XDomain removal and resume-time readdressing are subtle and easy to regress.
  - `icm_request()` translates `res.err == 1` to `-EIO`; this assumes a special internal error convention from the cfg layer.
  - Runtime PM veto handling (`icm_veto_begin/end`) must stay balanced to avoid power-management leaks.
  - Some generation-specific paths depend on firmware timing and large polling windows; failures degrade to topology loss or timeouts.
- Study notes: read by hardware generation slices. First study common RPC/lifecycle helpers, then one ops family (`FR`, `TR`, `ICL`) end to end.
