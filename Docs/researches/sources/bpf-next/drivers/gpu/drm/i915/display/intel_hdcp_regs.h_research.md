# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_regs.h

Source group: `group-001662-7da9d058e519`
Grouped report: `Docs/researches/groups/group-001662-7da9d058e519_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_regs.h`
- Purpose: register map and bit definitions for i915 HDCP 1.4/2.2 hardware blocks.
- Important symbols/configuration: `TRANS_HDCP()` chooses transcoder-based vs port-based addressing on display version >= 12; macros like `HDCP_CONF()`, `HDCP_STATUS()`, `HDCP2_CTL()`, `HDCP2_STATUS()`, `HDCP_REP_CTL`, and `HDCP_SHA_V_PRIME()` abstract generation-specific MMIO layout. Bitfields define key load triggers/status, repeater/SHA controls, auth/encryption state, and HDCP2 link/stream status.
- Dependencies: `intel_display_reg_defs.h` MMIO helpers/macros such as `_MMIO`, `_MMIO_TRANS`, `_PICK`, `REG_BIT`, and `REG_GENMASK`.
- Integration role: consumed directly by `intel_hdcp.c` and HDMI/DP transport code for authentication sequencing, encryption enablement, repeater hashing, and integrity checks.
- Risks and study notes: several registers are reused across generations with different addressing rules; comments note spec ambiguity (`HDCP_DDIE_SHA1_M0 /* Bspec says 5? */`), so hardware docs matter; mistakes here would silently break crypto flow despite compiling cleanly.
