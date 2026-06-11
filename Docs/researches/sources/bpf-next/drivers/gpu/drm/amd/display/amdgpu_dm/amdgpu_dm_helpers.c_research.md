# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_helpers.c

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_helpers.c`
- Purpose: collection of DM helper implementations spanning EDID parsing/quirks, DPCD/AUX/I2C transport, MST payload management, DSC enable writes, panel config overrides, DTN log buffering, test-pattern handling, MCCS/FreeSync monitor control, and a few DMUB/memory helpers.
- Important symbols:
  - EDID path: `dm_helpers_parse_edid_caps()`, `apply_edid_quirks()`, `dm_helpers_read_local_edid()`, ACPI/VBIOS fallback readers.
  - MST payload management: `fill_dc_mst_payload_table_from_drm()`, `dm_helpers_dp_mst_write_payload_allocation_table()`, `dm_helpers_dp_mst_send_payload_allocation()`, `dm_helpers_dp_mst_update_mst_mgr_for_deallocation()`.
  - Transport helpers: `dm_helpers_dp_read_dpcd`, `dm_helpers_dp_write_dpcd`, `dm_helpers_submit_i2c`, `dm_helper_dmub_aux_transfer_sync`, `dm_helpers_dmub_set_config_sync`.
  - DSC control: `dm_helpers_dp_write_dsc_enable()` with Synaptics-specific workaround path `write_dsc_enable_synaptics_non_virtual_dpcd_mst()` / `apply_synaptics_fifo_reset_wa()`.
  - DTN logging: `dm_dtn_log_begin`, `dm_dtn_log_append_v`, `dm_dtn_log_end`.
  - MCCS/FreeSync: `dm_helpers_read_mccs_caps()`, `mccs_operation_vcp_request()`, `mccs_operation_vcp_set()`, `dm_helpers_mccs_vcp_set()`.
- Dependencies:
  - DRM EDID, AUX, MST, and DP test-pattern helpers; AMD DC sink/link/panel structures; VBIOS and ACPI video interfaces; DMUB and GPU-memory allocation hooks.
  - Some functions are intentional stubs/TODOs (`dp_update_branch_info`, `dp_mst_poll_pending_down_reply`, `dp_write_hblank_reduction`, `dm_set_dcn_clocks`, fullscreen/HDR helpers, branch bandwidth update).
- Integration role: this is DM’s adapter layer between generic DRM/kernel facilities and DC’s callback-heavy helper ABI. Many DC operations depend on these helpers being wired into `dc_context`.
- Risks:
  - Several helpers assume `link->priv` is a live `amdgpu_dm_connector`; failures often return `false`, but some paths use `BUG_ON` or limited recovery.
  - Synaptics workaround code performs vendor-specific remote-command sequences over DPCD with fixed retries and magic offsets; fragile but clearly isolated.
  - EDID read retries and ACPI/VBIOS fallback behavior materially affect sink capability discovery and quirks.
- Study notes:
  - `apply_edid_quirks()` is the main policy table for panel-specific behavior changes in this subset.
  - `dm_helpers_dp_handle_test_pattern_request()` shows how compliance-test DPCD requests mutate live stream timing and clock assumptions.
  - The MST helpers are the clearest place to see how DRM MST payload state is translated into DC’s `dc_dp_mst_stream_allocation_table`.
