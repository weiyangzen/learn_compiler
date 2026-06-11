## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated AMD DCN 3.2.0 register shift/mask header. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used to program display hardware registers in the AMDGPU DRM driver. The visible portion covers HUBP/HUBPREQ/HUBPRET/CURSOR blocks for display pipes 1, 2, and the start of pipe 3, plus the tail of pipe 0 cursor/read-line definitions.

Important symbol families:

- `CURSOR0_0_*`, `CURSOR0_1_*`, `CURSOR0_2_*`: cursor control, surface address, size, position, hot spot, stereo, memory power, and display metadata (`DMDATA`) fields.
- `HUBP1_*`, `HUBP2_*`, `HUBP3_*`: hub pipe surface configuration, viewport dimensions, request-size configuration, blank/reset/status control, clock control, virtual-memory page config, MALL usage, and measurement/status fields.
- `HUBPREQ1_*`, `HUBPREQ2_*`, `HUBPREQ3_*`: request-path registers for pitch, VMID, primary/secondary surface addresses, metadata surface addresses, DCC/TMZ surface control, flip control/interrupts, in-use surface tracking, TTU/QoS, VM aperture/TLB, prefetch, vblank/flip/nominal timing parameters, cursor request timing, memory power, UCLK p-state forcing, and status.
- `HUBPRET1_*`, `HUBPRET2_*`: return/readout-path registers for DET buffer routing, memory power, read-line control/value/status, and vblank/read-line interrupts.

Dependencies are implicit: this header has no functions, includes, types, or executable logic in the chunk. Its consumers are expected to combine these constants with register access helpers/macros elsewhere in the AMD display driver. The naming convention encodes hardware block, instance number, register, field, and whether the value is a shift or mask.

Integration role: this file is ABI/binary-tooling-relevant at the hardware interface level. Driver code uses these constants to construct 32-bit register values for DCN 3.2 display pipelines. Correct masks and shifts are essential for scanout setup, cursor programming, flip scheduling, display memory request timing, VM/TLB configuration, power gating, MALL behavior, and interrupt/status handling.

Risks:

- Constants are hardware-contract data; hand edits are risky and can silently break display bring-up or power/timing behavior.
- Repeated per-pipe blocks are nearly identical but instance-prefixed, so copy/paste mistakes are easy to miss.
- Several fields occupy high bits, including signficant status/control bits such as underflow clear, VM done, flip active, and p-state/status bits; incorrect writes could clear status or force bad power states.
- Address fields are split into low `0xFFFFFFFFL` and high `0x0000FFFFL` portions; consumers must compose physical/GPU addresses correctly.
- This is only a chunk: file guards, generator comments, register address definitions, and adjacent pipe/block coverage are not visible here.

Study notes:

- Treat this as generated register metadata, not business logic.
- Pair each `__SHIFT` with its matching `_MASK` when decoding or constructing fields.
- The visible pattern shows per-pipe replication: pipe 1 and 2 have complete HUBP/HUBPREQ/HUBPRET/CURSOR groups; pipe 3 begins with HUBP/HUBPREQ and is truncated.
- Key display concepts exposed here include DCC compression, TMZ protection, VMID/aperture/TLB setup, vblank/flip timing, QoS/TTU delivery timing, MALL cache usage, and cursor/DMDATA fetch behavior.
