# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme1_ctrl_regs.h

Source group: `group-000991-df6af50af6d6`
Grouped report: `Docs/researches/groups/group-000991-df6af50af6d6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme1_ctrl_regs.h`
Purpose: auto-generated register address map for `MME1_CTRL`, structurally parallel to `MME0_CTRL` but based at the MME1 address window (`0xE0000+`).

Important symbols/configuration:
- Same descriptor-programming families as `MME0_CTRL`:
  - `ARCH_*` tensor/base/AGU/descriptor registers
  - runtime control/status/interrupt/protection/PCU/debug registers
  - replicated `SHADOW_0..3` banks
- Base offsets differ from MME0, but the naming and ordering are effectively mirrored.

Dependencies:
- Standalone macro header consumed by Gaudi driver code, and aggregated by `gaudi_regs.h`.

Integration role:
- Provides per-instance MMIO offsets for the second MME engine.
- The strong one-to-one naming parity with `MME0_CTRL` supports shared driver logic parameterized by base/block identity.

Risks:
- Because this file closely mirrors `MME0_CTRL`, copy/paste bugs across instances are a real maintenance hazard in consumers.
- No semantic distinction is encoded beyond the `MME1` prefix and base address.
- Auto-generated status means edits belong in the generator/spec source, not here.

Study notes:
- Best read as “MME0 control map shifted to a new base.” Comparing `MME0_CTRL` and `MME1_CTRL` is useful to confirm which fields are instance-invariant versus instance-local.
- The duplicated shadow-bank structure suggests identical execution programming semantics across MME instances.
