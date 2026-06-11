# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_compat_css20.h

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_compat_css20.h`
- Purpose: public interface and shared CSS 2.0 data structures for the compatibility layer.
- Important symbols/configuration: continuous-mode constants like `ATOMISP_CSS2_NUM_OFFLINE_INIT_CONTINUOUS_FRAMES`, fallback MIPI buffer sizes `CSS_MIPI_FRAME_BUFFER_SIZE_{1,2}`, stream state enum `atomisp_css_stream_state`, and `struct atomisp_stream_env`, which is the per-input-stream state container used throughout the driver.
- Dependencies: includes CSS ABI headers (`ia_css.h`, `ia_css_types.h`, `ia_css_acc_types.h`, `sh_css_legacy.h`) and V4L2 mediabus types.
- Integration role: defines the layout expected by `atomisp_compat_css20.c` and referenced from `atomisp_internal.h`; exports selected CSS helper entry points and debug hooks to the rest of the driver.
- Risks: this header exposes large CSS-owned structs directly, so any CSS ABI drift has broad impact; `ATOMISP_CSS2_PIPE_MAX` is defined here but much of the code elsewhere keys off `IA_CSS_PIPE_ID_NUM`, so local constants are not the primary source of truth.
- Study notes: `struct atomisp_stream_env` is the key type to memorize; most higher-level behavior is just controlled mutation of its `stream_config`, `pipe_configs`, `pipes`, and `stream_state`.
