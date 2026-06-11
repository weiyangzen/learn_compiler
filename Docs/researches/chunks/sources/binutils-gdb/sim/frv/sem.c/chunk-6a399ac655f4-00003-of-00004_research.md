## `sources/binutils-gdb/sim/frv/sem.c` (chunk)

This chunk is the FR-V simulator’s semantic implementation layer for media/SIMD-style instructions and accumulator operations. Each `SEM_FN_NAME(frvbf,...)` function executes one decoded instruction against `SIM_CPU`, using `ARGBUF` field layouts (`sfmt_*`) plus `SEM_NEXT_VPC` for PC advance. The code ends with the tail of `sem_fns[]`, which maps opcode IDs such as `FRVBF_INSN_MQMACHS` to these handlers, so this file sits directly on the decode-to-execute boundary.

Important symbols and patterns:
- Register access is macro-driven: `GET_H_FR_INT`, `GET_H_FR_HI/LO`, `GET_H_ACC40S/U`, `GET_H_ACCG`, `CPU(h_cccr[..])`, `CPU(h_fccr[..])`.
- Writes are deferred through simulator queue helpers like `sim_queue_fn_hi_write`, `sim_queue_fn_si_write`, `sim_queue_fn_di_write`, and logged with `CGEN_TRACE_RESULT`.
- `abuf->written` bitmasks track which architectural destinations were touched; many handlers first “re-queue” source registers with `frv_ref_SI(...)` before partial writes, which looks like hazard/state-preservation bookkeeping for overlapped subregister updates.
- Guards are pervasive: `frvbf_media_register_not_aligned`, `frvbf_media_acc_not_aligned`, `frvbf_media_cr_not_aligned`, `frvbf_check_acc_range`, and `frvbf_media_overflow`.

Visible instruction families:
- Packed halfword shifts/rotates/combine: `msrahi`, `mdrotli`, `mcplhi`, `mcpli`, `mqsllhi`, `mqsrahi`.
- Saturating packed arithmetic and comparisons, with signed/unsigned and conditional/quad variants: `maddhss`, `maddhus`, `msubhss`, `msubhus`, `cmadd*`, `cmsub*`, `mqadd*`, `mqsub*`, `cmqadd*`, `cmqsub*`, `mcmpsh`, `mcmpuh`, `msaths`, `msathu`, `mqsaths`.
- Specialized lane-wise media ops: `mabshs`, `mqlclrhs`, `mqlmths`, `mexpdhw`, `mexpdhd`.
- Data rearrangement/packing: `mpackh`, `mdpackh`, `munpackh`, `mdunpackh`, `mbtoh`, `mhtob`, `mbtohe`.
- Accumulator arithmetic and MAC pipelines over signed/unsigned 40-bit accumulators: `maddaccs`, `msubaccs`, `mdaddaccs`, `mdsubaccs`, `masaccs`, `mdasaccs`, `mmul*`, `mmach*`, `mqmul*`, `mqmach*`, `mqxmach*`, `mcpx*`, `mqcpx*`, plus conditional forms.
- Control-ish helpers/placeholders: `mnop`, `fnop`, `mclracc_*`, `mrdacc`, `mrdaccg`, `mwtacc`, `mwtaccg`, `mcop1`, `mcop2`.

Dependencies and integration role:
- This code depends on a larger CGEN/binutils simulator framework: opcode enums, field format structs, arithmetic macros (`ADDDI`, `EXTHIDI`, `ZEXTHIDI`, `MAKEDI`, etc.), and helper callbacks for exceptions/overflow.
- The implementation is tightly coupled to FR-V subregister layout: many handlers treat one integer register as packed halfwords/bytes and quad forms require even register indices.
- Conditional instructions use `CPU(h_cccr[CCi]) == (cond | 2)` as their execution gate; compare instructions write `CPU(h_fccr[..])` with encoded relation values (`2`, `4`, `8`, fallback `1`).

Risks and audit points:
- The file is highly repetitive and macro-heavy, so signed/unsigned or lane-order copy/paste mistakes would be hard to spot. The paired `*hss/*hus`, `mq*`, and conditional variants deserve diff-based auditing.
- Saturation bounds are embedded as literals/macros (`32767`, `-32768`, `65535`, `MAKEDI(127, 0xffffffff)`, `MAKEDI(255, 0xffffffff)`); correctness depends on matching FR-V architectural width and signedness exactly.
- Alignment checks vary by instruction family (`FRk` even, `ACC40Sk` multiple-of-2 or 4, `FCCk` even). These are easy regression points if instruction formats change.
- Some unsigned accumulator paths still write through `frvbf_h_acc40S_set` in visible code (`mcpxru`, `mcpxiu`, `mqcpxru`, `mqcpxiu`), which may be intentional reuse or a subtle type-path inconsistency worth verifying against surrounding definitions.

Study notes:
- Read this chunk as generated semantic templates rather than hand-written algorithms; most handlers follow: validate alignment/range -> compute temporary lane values -> saturate/queue writes -> set `written`.
- The best anchors for understanding are the helper families: `GET_H_FR_*`/`GET_H_ACC*`, `sim_queue_fn_*_write`, and overflow/alignment callbacks.
- `sem_fns[]` confirms the simulator dispatch model: decoded instruction enum selects one semantic executor, so any bug here directly changes simulated ISA behavior.
