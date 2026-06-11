# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-gen1.h

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-gen1.h`
Purpose: Gen1 VFE interface contract and a few shared helpers/prototypes.

Important symbols/configuration:
- `struct vfe_hw_ops_gen1` defines the Gen1-specific register/programming surface: WM routing, CAMIF control, IRQ setup, QoS/DS, framedrop, ping/pong addresses, UB allocation, and halt handling.
- `vfe_calc_interp_reso()` is a small inline scaler helper returning interpolation mode buckets based on `input/output`.
- Declares `vfe_gen1_enable`, `vfe_gen1_disable`, `vfe_gen1_halt`, `vfe_word_per_line`, `vfe_isr_ops_gen1`, and `vfe_video_ops_gen1`.

Dependencies:
- Depends on generic `camss-vfe.h` types such as `struct vfe_device`, `struct vfe_line`, `struct vfe_output`, and `enum vfe_line_id`.

Integration role:
- Serves as the ABI between generic VFE code and per-SoC Gen1 register backends (`vfe_ops_4_1`, `vfe_ops_4_7`, etc. elsewhere).

Risks:
- The ops table is wide and imperative; missing or inconsistent backend implementations would break runtime sequencing subtly.
- Comments have a small typo: the halt prototype block says `vfe_gen1_enable - Halt VFE module`.

Study notes:
- Use this file as the map for what Gen1 backends must implement before reading a specific `vfe_ops_*` backend.
