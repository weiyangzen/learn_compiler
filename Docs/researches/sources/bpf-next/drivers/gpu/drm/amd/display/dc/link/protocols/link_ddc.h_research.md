# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_ddc.h

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_ddc.h`
- Purpose: public interface for the DDC/AUX service layer.
- Important exports: lifecycle (`link_create_ddc_service`, `link_destroy_ddc_service`), transport control (`set_ddc_transaction_type`, `link_query_ddc_data`, `link_aux_transfer_with_retries_no_mutex`, `link_aux_transfer_raw`), retimer helpers, SCDC helpers, and `try_to_configure_aux_timeout()`.
- Configuration/constants: defines AUX timeout defaults, defer-delay workarounds, and `EDID_SEGMENT_SIZE`; these constants are consumed directly by the `.c` implementation.
- Dependencies: only includes `link_service.h`, so the header is positioned as a shared protocol-facing API rather than a hardware-specific one.
- Integration role: this is the protocol boundary used by DP capability detection, training, HDMI SCDC management, and any code needing raw DDC pin access.
- Risks/study notes: header comment warns `link_aux_transfer_with_retries_no_mutex()` requires DM-side mutexing, so callers must understand locking context.
