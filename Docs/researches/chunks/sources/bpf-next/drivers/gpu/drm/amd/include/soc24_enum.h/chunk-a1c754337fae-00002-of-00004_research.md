## `sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h`

Partial view of a large AMD SoC24 GPU register-enum header. This chunk contains only constant definitions: `typedef enum` blocks and a few `#define` register-field constants. There are no functions, structs, includes, or executable logic visible here.

Purpose: provide symbolic names for hardware register field values used by AMDGPU/DC display, audio, command processor, graphics frontend, cache, memory, and performance-counter programming. The values are fixed numeric ABI-like encodings for MMIO/register packets, so correctness depends on exact names and integer assignments.

Important visible groups:

- DisplayPort/display pipeline:
  - `DP_STREAM_ENC_*`, `ENUM_DP_SYM32_ENC_*`, `ENUM_DP_DPHY_SYM32_*`
  - Cover stream reset/active state, audio mute, CRC validity, component depth, pixel encoding, GSP payload/trigger behavior, lane count, link training/test-pattern modes, scheduler status, stream override, and PHY output mode.
- Audio/display I/O:
  - `APG_*`, `DCIO_*`, `DCIOCHIP_*`, `PWRSEQ_*`
  - Cover audio CRC/debug modes, DTO rates/divisors, GPIO/I2C/AUX tuning, UNIPHY muxing, HPD masks, genlock/swaplock masks, backlight PWM, and panel power sequencing.
- Azalia/HDA audio:
  - `AZ*`, `AZALIA_*`, `OUTPUT_STREAM_DESCRIPTOR_*`
  - Cover CORB/RIRB sizes, controller reset/status bits, stream synchronization, codec converter format fields, channel counts, sample rates, mute controls, pin/widget capabilities, unsolicited responses, and output stream run/reset/error/interrupt fields.
- DSC/DWB display blocks:
  - `DSCC_*`, `DSCCIF_*`, `DWB_*`, `DWBCP_*`
  - Cover DSC enable/version/line-buffer/component-depth fields, display writeback CRC/overflow/memory power, gamut remap, OGAM LUT configuration, and frame capture modes.
- RDPCS/RDPCSTX PHY/transport:
  - `RDPCSTX_*`, `RDPCS_*`, `RPDCSTX_*`
  - Cover clock gating/enables, SRAM/TX resets, FIFO status and masks, DP-alt toggles, PHY mux/ref/rate/width/power-state values, lane packing/bit-ordering, and test clock selection.
- Graphics/command processor/perf:
  - `RLC_*`, `GE*`, `VGT_*`, `CH*`, `GRBM_*`, `CP*`, `GCRPerfSel`, `GC_EA_CPWD_*`, `GCVML2_*`, `GCUTCL2_*`
  - Cover RLC doorbell/perf/SPM commands; geometry engine perf counters; VGT primitive, event, tessellation, draw-source/type, and index modes; cache hierarchy perf selectors; GRBM busy-source selectors; CP latency/perf window selectors and scratch atomic ops; GCR request classes; VM/L2 generic event selectors.
- Color buffer/pixel backend:
  - `BlendOp`, `BlendOpt`, `CBMode`, `CBPerf*`, `CombFunc`, `MemArbMode`
  - Cover blend factors/combiner behavior, CB modes, clear/op filters, and a large set of CB performance events including cache, export, blend, format, and event counters.
- Primitive hub:
  - `PH_PERFCNT_SEL`
  - Very large perf-selector enum for shader/primitive hub arbitration, FIFO, event, EOP, deallocation, and per-SC/per-PA activity signals. The chunk cuts off inside this enum.

Notable `#define` constants visible:

- COMP field widths: `CSDATA_TYPE_WIDTH`, `CSDATA_ADDR_WIDTH`, `CSDATA_DATA_WIDTH`, `CSCNTL_TYPE_WIDTH`, `CSCNTL_ADDR_WIDTH`, `CSCNTL_DATA_WIDTH`.
- Graphics thread id width: `GSTHREADID_SIZE`.
- CP queue/interrupt/config address constants: `IQ_QUEUE_SLEEP`, `IQ_OFFLOAD_RETRY`, `IQ_SCH_WAVE_MSG`, `IQ_DEQUEUE_RETRY`, `IQ_INTR_TYPE_*`, `VMID_SZ`, `CONFIG_SPACE_*`, `UCONFIG_SPACE_*`, `PERSISTENT_SPACE_*`, `CONTEXT_SPACE_*`.

Dependencies and integration role: this header is a shared hardware-definition dependency. Other AMDGPU kernel code can include it to write readable register programming code instead of raw literals. The constants likely pair with generated register offset/mask/shift headers, but those companion files are not visible in this chunk.

Risks:

- Numeric values are hardware contract values; changing even a name-value mapping can break register programming or command packet encoding.
- Many enum names are generic or duplicated in meaning, e.g. multiple `ENABLE_ENUM`, `POWER_STATE_ENUM`, `MEM_PWR_*`, and repeated Azalia format enums. Include-order/name-collision risk is real because these are plain C enum tags/constants in the global namespace.
- Several values are explicitly reserved; callers must not treat dense enum ranges as all valid modes.
- Some identifiers contain apparent typos preserved from hardware docs, such as `STEAM_STOPPED`, `CAPABLILITY`, `PROCESING`, and mixed-case `RDPCS_TEST_CLK_SEL_REF_DIG_FR_clk`; avoid “cleaning” them without checking all users.
- This chunk begins and ends mid-file, so header guards, includes, preceding enums, and trailing enum completion are not visible.

Study notes: read this as generated hardware ABI data, not hand-authored application logic. The useful learning path is to map each enum family to a GPU block, then find call sites that program corresponding registers. For compiler or binary-tooling work, the key point is that these constants define stable symbolic encodings used when producing or decoding GPU command/register state.
