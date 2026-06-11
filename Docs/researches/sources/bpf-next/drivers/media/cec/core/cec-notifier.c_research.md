# Research: sources/bpf-next/drivers/media/cec/core/cec-notifier.c

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/core/cec-notifier.c`
- Purpose: connector/HDMI-side notifier registry that propagates connector info and physical-address changes between HDMI providers and CEC adapters.
- Important symbols: `struct cec_notifier`, global notifier list, `cec_notifier_conn_register/unregister`, `cec_notifier_cec_adap_register/unregister`, `cec_notifier_set_phys_addr`, `cec_notifier_set_phys_addr_from_edid`, and `cec_notifier_parse_hdmi_phandle`.
- Dependencies/integration: uses `kref`, device-tree phandles, optional I2C/OF lookup, DRM EDID parsing, and calls into adapter APIs like `cec_s_phys_addr` and `cec_s_conn_info`.
- Risks: matching is by `(hdmi_dev, port_name)` tuple, so wrong connector naming silently misroutes notifications; lock ordering is simple but shared mutable state (`cec_adap`, `phys_addr`, `conn_info`) spans two subsystems.
- Study notes: drivers with separate HDMI and CEC blocks generally register both sides against the same notifier object to synchronize connector metadata.
