## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`

This chunk is the tail of an AMDGPU generated/default-register header for GC 11.0.0 hardware. It defines reset/default values for indirect GPU registers as C preprocessor macros, grouped by `addressBlock` comments.

Important visible symbols are all `*_DEFAULT` macros. The visible groups include fixed-pattern performance counter defaults, `secacind` defaults (`ixSE_CAC_ID_DEFAULT`, `ixSE_CAC_CNTL_DEFAULT`), a large `grtavfsind` range (`ixRTAVFS_REG0_DEFAULT` through `ixRTAVFS_REG194_DEFAULT`), and `sqind` shader queue debug/wave-state defaults such as `ixSQ_WAVE_ACTIVE_DEFAULT`, `ixSQ_WAVE_STATUS_DEFAULT`, `ixSQ_WAVE_PC_LO_DEFAULT`, `ixSQ_WAVE_EXEC_LO_DEFAULT`, and `ixSQ_WAVE_EXEC_HI_DEFAULT`.

Most values are `0x00000000`, but several RTAVFS registers have nonzero defaults: early registers use `0x01000000`, `ixRTAVFS_REG32` through `ixRTAVFS_REG42` use `0x000000ff`, `ixRTAVFS_REG43` and `ixRTAVFS_REG44` contain distinctive calibration-looking constants, and later ranges mix `0x01000000`, `0x00000100`, and sparse nonzero values such as `ixRTAVFS_REG189_DEFAULT 0x0007d12c` and `ixRTAVFS_REG193_DEFAULT 0x00000001`. `ixSE_CAC_CNTL_DEFAULT` is also nonzero at `0x000000ff`.

There are no functions, structs, includes, or runtime logic in this visible portion. Integration is by textual inclusion: other AMDGPU GC register code can use these macros when comparing, programming, dumping, or documenting expected hardware register reset state.

Risks are typical for generated hardware headers: a wrong constant can silently misconfigure hardware or invalidate diagnostics, and renaming/removing a macro can break users that rely on exact register names. The first visible line appears truncated by the chunk boundary (`FIXED_PATTERN_PERF_COUNTER_5_DEFAULT` lacks the leading `#define ix...` in the provided view), so it should not be treated as representative of the actual full file without checking the preceding bytes. The file closes with `#endif`, indicating this is the end of a guarded header.

Study notes: read this as data, not behavior. The `addressBlock` comments are the main structure. For ABI/binary-tooling work, the macro names and literal hex values are the meaningful interface because downstream code may compile these constants directly into register programming or validation paths.
