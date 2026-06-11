# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-vbif.h

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-vbif.h`
Purpose: Public declarations for VBIF register access and VBIF preset application.

Important symbols/configuration:
- Exposes `vfe_vbif_write_reg()` and `vfe_vbif_apply_settings()`.

Dependencies:
- Pulls in `camss-vfe.h` for `struct vfe_device`.

Integration role:
- Lightweight header used by any VFE backend or init path that needs VBIF tuning.

Risks:
- No symbolic register definitions are exported here; consumers rely on the `.c` implementation only.

Study notes:
- Header is purely declarative; behavior is entirely in `camss-vfe-vbif.c`.
