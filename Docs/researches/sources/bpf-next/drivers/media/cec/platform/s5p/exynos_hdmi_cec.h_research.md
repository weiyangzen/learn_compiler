# Research: sources/bpf-next/drivers/media/cec/platform/s5p/exynos_hdmi_cec.h

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/s5p/exynos_hdmi_cec.h`
- Purpose: low-level public interface between the main S5P CEC driver and Exynos HDMI CEC register-control helpers.
- Important symbols: prototypes for divider setup, RX/TX interrupt mask control, reset helpers, threshold programming, packet copy, status/pending-bit access, and RX buffer extraction.
- Dependencies/integration: depends on `struct s5p_cec_dev` from `s5p_cec.h` and `regmap` for PMU access. This header is the contract consumed by `s5p_cec.c`.
