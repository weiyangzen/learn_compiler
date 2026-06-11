# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_qm_masks.h

Source group: `group-000991-df6af50af6d6`
Grouped report: `Docs/researches/groups/group-000991-df6af50af6d6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_qm_masks.h`
Purpose: auto-generated bitfield definitions for the `MME0_QM` queue manager registers. It provides `*_SHIFT`/`*_MASK` pairs for global config, queues, completion queues, command processor, arbiter, clock gating, rate limiting, and error reporting.

Important symbols/configuration:
- Global enable/stop/flush and protection:
  - `MME0_QM_GLBL_CFG0/1_*`
  - `MME0_QM_GLBL_PROT_*`
  - `MME0_QM_GLBL_ERR_CFG_*`
- Security properties:
  - `...SECURE_PROPS_*_ASID/MMBP`
  - `...NON_SECURE_PROPS_*_ASID/MMBP`
- Queue programming:
  - PQ/CQ base, size, PI/CI, credits, inflight counts, empty/busy bits
- CP/control-path state:
  - fence counters/data, message bases, current instruction, barrier config, debug, stop/fence-progress/error bits
- Arbiter:
  - master/slave enable, credits, WRR weights, choice watchdog/fullness, error cause/message enable
- Power/perf:
  - `CGM_*`, local-range, strict priority, read/write rate-limiter, AXCACHE, indirect gateway APB status.

Dependencies:
- Paired with `mme0_qm_regs.h`; masks are meaningful only when applied to the corresponding register offsets.

Integration role:
- Supplies the field-level ABI needed for read-modify-write of the MME0 queue manager.
- Enables driver code to configure queue topology, security tags, arbitration, and error handling without magic bit constants.

Risks:
- Some register families exist in `_0.._4` forms, but several mask blocks are generic or named after a single representative register; callers must map them to the correct indexed offset.
- Field names expose hardware concepts but not legal value ranges beyond mask width.
- Any mismatch with the paired `*_regs.h` generation would be hard to detect at compile time.

Study notes:
- Read this alongside `mme0_qm_regs.h`: offsets answer “where”, masks answer “which bits”.
- The block structure is hierarchical: global config -> PQ/CQ rings -> CP -> arbiter -> CGM/rate-limit/debug.
