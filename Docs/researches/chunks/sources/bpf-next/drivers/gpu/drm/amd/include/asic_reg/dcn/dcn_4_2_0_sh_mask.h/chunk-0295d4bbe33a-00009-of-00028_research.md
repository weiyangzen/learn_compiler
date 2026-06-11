## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks, mainly for HUBP/HUBPREQ/HUBPRET/cursor/perfmon blocks for display pipes 1, 2, and the start of pipe 3. These constants are consumed by driver code that writes or reads memory-mapped display hardware registers.

Important symbol groups visible here:

- `HUBP1_*`, `HUBP2_*`, `HUBP3_*`: HUBP surface, tiling, viewport, request sizing, clock, MALL, debug, measurement, and status bitfields.
- `HUBPREQ1_*`, `HUBPREQ2_*`, partial `HUBPREQ3_*`: request-side surface pitch, VMID, primary/secondary surface and metadata addresses, DCC/TMZ control, flip control, TTU/QoS timing, VM/TLB, prefetch, vblank/flip/nominal delivery, memory power, UCLK pstate, and status registers.
- `HUBPRET1_*`, `HUBPRET2_*`: return/read-line control, interrupts, memory power, crossbar/source packing controls.
- `CURSOR0_1_*`, `CURSOR0_2_*`: cursor enable/mode/address/size/position/hotspot/stereo, cursor memory power, DMDATA, and HUBP 3D LUT address/control fields.
- `DC_PERFMON7_*`, `DC_PERFMON8_*`: perf counter selection, state, run/stop control, interrupt status/ack, and high/low counter value masks.

Dependencies are implicit C preprocessor use only: no functions, structs, includes, or executable logic appear in this chunk. Integration likely relies on adjacent address-definition headers and AMD display register access helpers that combine `*_SHIFT` and `*_MASK` names with generated register tables. The pipe-index suffixes show repeated register layouts across hardware instances, so consumers must match the correct instance prefix to the register address block.

Risks and caveats:

- The chunk starts mid-definition (`_DCHUBP_MALL_CONFIG__USE_MALL_SEL_MASK`) and ends mid-symbol (`HUBPREQ3_DCSURF_SECONDARY_SURFACE_ADDRES`), so this is not a complete view of the header.
- These constants are hardware ABI: wrong masks or shifts can silently corrupt register programming.
- Several fields have write-clear/status semantics by name, such as `*_CLEAR`, `*_STATUS`, `*_INT_ACK`; callers must not treat all fields as ordinary writable configuration.
- Address fields are split low/high with high masks commonly `0x0000FFFFL`; callers need correct 64-bit address packing outside this header.
- Pipe 1 and 2 layouts are nearly identical; copy/paste or generated-prefix errors are easy to miss.

Study notes: read this as a register map, not normal application code. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Related fields are grouped under comments matching hardware register names and `addressBlock` comments. For understanding behavior, pair these masks with the driver code that uses the same prefixes, especially flip handling, VM/TLB setup, MALL status, cursor/DMDATA setup, and perfmon programming.
