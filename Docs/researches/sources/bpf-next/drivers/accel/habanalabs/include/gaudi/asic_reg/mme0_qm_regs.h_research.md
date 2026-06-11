# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_qm_regs.h

Source group: `group-000991-df6af50af6d6`
Grouped report: `Docs/researches/groups/group-000991-df6af50af6d6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_qm_regs.h`
Purpose: auto-generated MMIO offset map for the `MME0_QM` queue manager block.

Important symbols/configuration:
- Global region starts at `0x68000`:
  - `GLBL_CFG0/1`, `GLBL_PROT`, `GLBL_ERR_CFG`, security/non-secure props, status, message enables
- Producer queues:
  - four PQ instances with base/size/PI/CI/config/status/user fields
- Completion queues:
  - five CQ instances with config/status/pointer/size/control/FIFO count fields
- Command processor:
  - per-CQ message base registers, LDMA offsets, fence data/counters, CP status/current instruction/barrier/debug/user fields
- Arbiter block around `0x68A00`:
  - config, WRR weights, master credits, choice offsets, slave/master linkage, error/status registers
- CGM/range/rate-limit/debug tail:
  - `CGM_*`, `LOCAL_RANGE_*`, strict-priority, HBW/LBW rate limiting, indirect APB gateway, global error address/data, mem-init-busy.

Dependencies:
- Intended to pair with `mme0_qm_masks.h` for bitfield access.
- Included transitively by `gaudi_regs.h`.

Integration role:
- Defines the address layout for the MME0 work-submission and completion infrastructure.
- Bridges higher-level driver queue abstractions to physical MMIO programming.

Risks:
- Heavy index-based repetition (`_0.._4`, `_0.._31`) makes off-by-one and wrong-instance bugs plausible.
- The file encodes no stride abstractions; users must know which queues/register families are 4-way, 5-way, or 32-way.
- As generated source, local fixes should not be applied here.

Study notes:
- PQ count appears to be 4; CQ count appears to be 5; arbiter master-credit arrays run to 32.
- The address ranges segment cleanly by function, so grouping accesses by block region is a practical way to understand driver code.
