# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_common.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_common.h`
- Purpose: central shared header defining driver-wide constants, common enums, core device/context/buffer structs, format descriptors, buffer-size abstractions, and variant/version helper macros.
- Important symbols: `struct s5p_mfc_dev`, `struct s5p_mfc_ctx`, `struct s5p_mfc_variant`, codec mode enums, instance states, `s5p_mfc_hw_call`, version bits (`MFC_V*`), and helpers like `IS_MFCV6_PLUS`.
- Dependencies/integration: every major source file includes this; it is the internal API boundary between generic code, version-specific register headers, and per-codec logic.
- Risks/study notes: this file defines the state machine vocabulary used everywhere else. Pay special attention to buffer ownership fields (`src_queue`, `dst_queue`, `dec_dst_flag`) and variant-private buffer-size unions when tracing memory behavior.
