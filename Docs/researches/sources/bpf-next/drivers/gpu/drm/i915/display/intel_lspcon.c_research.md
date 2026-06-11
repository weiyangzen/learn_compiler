# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_lspcon.c

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_lspcon.c`
Purpose: LSPCON support for DP-to-HDMI 2.0 protocol converters, including detection, vendor-specific AUX/DPCD/I2C mode management, HDR capability checks, and AVI/HDR infoframe programming. Important symbols: vendor detection by OUI (`LSPCON_VENDOR_MCA_OUI`, `LSPCON_VENDOR_PARADE_OUI`), mode transitions via `lspcon_probe()/lspcon_change_mode()/lspcon_wait_mode()`, HDR capability via vendor-specific DPCD register, and vendor-specific AVI infoframe writers (`_lspcon_write_avi_infoframe_mca/parade`). Dependencies: DP AUX/DDC helpers, dual-mode/LSPCON helpers, HDMI infoframe pack/build helpers, Intel DP/HDMI encoder hooks, and DPCD reads/writes. Integration role: adapts a DP encoder path into an HDMI-facing sink configuration while keeping infoframe and resume behavior coherent. Risks/study notes: several hardcoded vendor protocol details and timeouts are critical; Parade needs block-based AVI IF writes plus kickoff handshakes, MCA uses byte writes and handled bits; resume logic includes a PCON-specific workaround for descriptor mismatches.
