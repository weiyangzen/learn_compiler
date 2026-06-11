# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_writeback.c

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_writeback.c`
Purpose: implements VKMS writeback connector support, including mode exposure, job preparation/cleanup, atomic validation, and handoff into the VKMS composer.

Important symbols/configuration: `vkms_wb_formats[]` is the allowed writeback format set. Core hooks are `vkms_wb_atomic_check`, `vkms_wb_connector_get_modes`, `vkms_wb_prepare_job`, `vkms_wb_cleanup_job`, `vkms_wb_atomic_commit`; public entry point is `vkms_enable_writeback_connector()`.

Dependencies/integration: uses DRM writeback APIs (`drmm_writeback_connector_init`, `drm_writeback_queue_job`, `drm_atomic_helper_check_wb_connector_state`) and VKMS compositor state (`vkms_output`, `vkms_crtc_state`, `vkms_set_composer`, `composer_lock`). Prepared jobs map GEM-backed FBs and store a private `vkms_writeback_job` in `job->priv`.

Risks/study notes: `atomic_commit()` assumes `connector_state->writeback_job` exists and dereferences it without an early null check; safety depends on helper-layer guarantees. Synchronization around `active_writeback` and `wb_pending` is spinlock-protected, so producer/consumer ordering with the composer thread is central. Size validation requires exact CRTC mode match, so no scaling/cropping writeback path exists here.
