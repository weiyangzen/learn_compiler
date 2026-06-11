# Research: sources/bpf-next/drivers/gpu/drm/arm/malidp_mw.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_mw.c`
Implements Mali-DP writeback (“memwrite”) connector state, mode validation, encoder atomic validation, connector registration, and commit-time handoff to hardware memwrite ops. Key symbols are `struct malidp_mw_connector_state`, `malidp_mw_encoder_atomic_check()`, `get_writeback_formats()`, and `malidp_mw_atomic_commit()`. Dependencies are DRM writeback helpers, DMA GEM address extraction, and `hw->enable_memwrite()/disable_memwrite()`; risks include the hard rejection of modifiers, size equality requirement with the CRTC mode, and one-time RGB→YUV coefficient initialization state living in duplicated connector state.
