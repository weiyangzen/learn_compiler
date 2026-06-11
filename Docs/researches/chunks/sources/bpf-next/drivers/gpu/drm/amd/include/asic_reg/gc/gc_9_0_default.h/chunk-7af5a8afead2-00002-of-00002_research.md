## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`

**Purpose:** Partial view of a C preprocessor header defining default reset/configuration values for AMD GC 9.0 GPU registers. The visible content is entirely `#define` constants with `_DEFAULT` suffix, grouped by `// addressBlock:` comments.

**Important symbols/configuration:** The chunk covers defaults for RLC/SPM performance monitoring, ATC/VM L2 perf counters, RLC control/power-gating state, graphics power/clock gating, UTCL2/VM shared virtualization registers, hypervisor/IOV registers, CAC accounting/weight registers, SQ wave debug registers, and DIDT throttling/stall controls. Notable nonzero defaults include `mmRLC_CNTL_DEFAULT 0x00000001`, `mmRLC_MEM_SLP_CNTL_DEFAULT 0x00020200`, `mmRLC_CGTT_MGCG_OVERRIDE_DEFAULT 0xffffffff`, `mmCGTS_SM_CTRL_REG_DEFAULT 0x00600200`, many `mmCGTT_*_CLK_CTRL_DEFAULT 0x00000100`, `ixGC_CAC_CNTL_DEFAULT 0x000001fe`, and repeated DIDT defaults such as `0x0000ff00`, `0x00ff00ff`, and `0x18800004`.

**Dependencies:** No includes, types, functions, or expressions are visible in this chunk. It depends only on the C preprocessor. The final `#endif` indicates an include guard or conditional region exists earlier in the file but is outside the provided chunk.

**Integration role:** These constants likely serve as hardware-register default tables for GC 9.0-related driver code. The `mm*` and `ix*` prefixes separate visible register naming families, while address-block comments provide organization for generated or hardware-spec-derived consumers. The values are ABI/hardware-contract relevant: downstream code may compare live register values, initialize blocks, or restore state using these exact constants.

**Risks:** Values are untyped macros, so consumers must handle 32-bit register width explicitly, especially for all-ones values like `0xffffffff`. Manual edits are risky because many patterns are repetitive but not uniform, for example `mmCGTS_CU1_TA_SQC_CTRL_REG_DEFAULT` differs from some other CU entries. Since this is a partial view, missing earlier definitions may contain related guards, comments, or generator metadata needed before modifying.

**Study notes:** Treat this as declarative hardware data, not executable logic. Focus on address-block grouping and repeated register families when navigating it. For changes, prefer comparing against the authoritative hardware register source or generated output rather than editing isolated constants by hand.
