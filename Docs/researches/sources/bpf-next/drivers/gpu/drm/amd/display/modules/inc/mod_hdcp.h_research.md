# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_hdcp.h

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_hdcp.h`
- Purpose: top-level public interface and common data model for the HDCP module.
- Important symbols/config: large `MOD_HDCP_STATUS_LIST`, per-link/per-display structs, DDC callback table `mod_hdcp_ddc_funcs`, PSP/DDC config `mod_hdcp_config`, policy bitfields in `mod_hdcp_link_adjustment_hdcp1/hdcp2`, event/output types, and the exported control API (`mod_hdcp_setup`, `mod_hdcp_add_display`, `mod_hdcp_process_event`, etc.).
- Dependencies: includes `os_types.h` and `signal_types.h`; downstream implementation files depend on this for structure layout and status taxonomy.
- Integration role: this is the contract between the HDCP module and the rest of DM/DC, including timers, transport hooks, display enumeration, and policy overrides.
- Risks/study notes: the status list is the canonical error vocabulary and must stay in sync with log helpers; bitfields and fixed limits (`MAX_NUM_OF_DISPLAYS`, `MAX_NUM_OF_ATTEMPTS`) encode policy, not just storage.
