## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`

Partial view of an AMDGPU MMHUB 1.7 register-offset header. The visible code is preprocessor-only: copyright/license text, include guard `_mmhub_1_7_OFFSET_HEADER`, and many `#define` constants mapping hardware register names to numeric offsets, each paired with a `*_BASE_IDX` macro currently set to `0`.

Important visible register groups:

- `mmhub_dagb_dagbdec0` through `mmhub_dagb_dagbdec5`, with commented base addresses `0x68000`, `0x68200`, `0x68400`, `0x68600`, `0x68800`, and `0x68a00`.
- Each `DAGB` block is highly regular, covering read clients `RDCLI0..15`, write clients `WRCLI0..15`, read/write control, GMI control, DAGB address/data path controls, virtual-channel controls, credit controls, pending-status registers, fatal-error registers, FIFO status, perf counters, and reserved slots.
- Offsets advance in aligned block ranges: `DAGB0` starts at `0x0000`, `DAGB1` at `0x0080`, through `DAGB5` at `0x0280`.
- `mmhub_ea_mmeadec0` starts at commented base `0x68c00`, with offsets visible from `0x0300` to `0x0415`.
- `mmhub_ea_mmeadec1` starts at commented base `0x69100`, with offsets visible from `0x0440`; the chunk ends mid-definition at `regMMEA1_EDC_CNT3`, so this source view is not syntactically complete.

The `MMEA` blocks define DRAM, GMI, and IO arbitration/addressing controls: client-to-group maps, group-to-VC maps, lazy timers, CAM controls, page/group burst controls, priority aging/queue/fixed/urgency/quantum controls, address normalization base/limit/offset registers, address decoder chip-select registers, masking, SDP arbitration/priority/credit registers, latency/perf counters, EDC, DSM, clock control, error status, and misc controls.

Dependencies are minimal in the visible chunk: there are no includes, functions, structs, or executable logic. Integration is through macro expansion by AMDGPU driver code or generated register-access helpers that need stable symbolic names for MMHUB 1.7 MMIO/register offsets.

Main risks are ABI/hardware-map correctness risks. Any wrong numeric value can redirect reads or writes to the wrong hardware register. The repeated generated pattern makes manual edits error-prone, and gaps in the offset sequence appear meaningful rather than accidental. The chunk is partial, so do not validate include-guard closure, full register coverage, or compile correctness from this view alone.
