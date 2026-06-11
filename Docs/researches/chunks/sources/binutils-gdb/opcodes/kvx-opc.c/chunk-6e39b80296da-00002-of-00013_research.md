## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is the KV3 v1 opcode-description data for binutils/GDB’s KVX target. It finishes the KV3 v1 reservation/resource tables, publishes `kvx_kv3_v1_core_info`, and then defines a large slice of `kvx_kv3_v1_optab[]`, the assembler/disassembler opcode table for ALU, LSU, BCU, TCA, and MAU instructions.

Important symbols and configuration visible here:
- `Reservation_kv3_v1_*_table[]`: per-instruction resource-usage matrices keyed by `kvx_kv3_v1_RESOURCE_MAX`, with resource columns such as `ISSUE`, `TINY`, `LITE`, `FULL`, `LSU`, `MAU`, `BCU`, `TCA`, `AUXR`, `AUXW`, `CRRP`, `CRWL`, `CRWH`, `NOP`.
- `kvx_kv3_v1_reservation_table_table[]`: indexed indirection from reservation enum to the concrete table.
- `kvx_kv3_v1_core_info`: binds the opcode table, core name `"kv3-1"`, resources, ELF core id, pseudo-op hook, reservation tables, and resource names into one target descriptor.
- `kvx_kv3_v1_optab[]`: each `struct kvxopc` entry defines mnemonic (`.as_op`), encoding words (`.opcode`, `.mask`, `.flags`), instruction length (`.wordcount`, `.coding_size`), bundling/reservation class, operand descriptors (`.format`), and assembly print form (`.fmtstring`).

Encoding/dependency patterns:
- Multiword encodings are systematic:
  - simple = 1 word / 32 bits
  - double = 2 words / 64 bits, usually adds `kvxOPCODE_FLAG_IMMX0`
  - triple = 3 words / 96 bits, usually adds `IMMX0` + `IMMX1`
- Functional-unit flags on extension words track the pipeline domain: `kvxOPCODE_FLAG_ALU`, `LSU`, or `MAU`.
- Operand decoding depends heavily on external operand descriptor objects such as `kv3_v1_registerw_opnd`, `kv3_v1_signed10_opnd`, `kv3_v1_upper27_lower10_opnd`, `kv3_v1_extend27_upper27_lower10_opnd`, `kv3_v1_splat32_opnd`, condition operands, and special-register classes.
- Bundling and reservation variants (`*_X`, `*_Y`) mirror longer encodings and seem to model wider issue/resource consumption.

Integration role:
- This is table-driven ISA definition data used by assembler/disassembler logic rather than executable algorithms.
- The visible instruction families span:
  - integer/vector ALU ops (`abs*`, `add*`, `and*`, `eor*`, `avg*`, `comp*`, `cmove*`)
  - branch/control (`call`, `cb`, `await`, `barrier`, `errop`)
  - LSU/atomic/cache ops (`acswap*`, `aladd*`, `alclr*`, `d1inval`, `dinvall`, `dtouchl`, `dzerol`, `fence`)
  - BCU alignment/copy ops (`aligno`, `alignv`, `xcopyo`, `xmovefo`)
  - MAU/floating-point/DSP ops (`cmul*`, `dot2*`, `crc*`, `fadd*`, `fcomp*`, `fdot2*`)
  - TCA conversion ops (`convdhv*`, `convwbv*`)
- `fmtstring` plus `.format` are the user-facing assembly contract; `.opcode`/`.mask` plus flags are the binary contract.

Risks and maintenance concerns:
- The data is highly repetitive and likely generated; manual edits are error-prone, especially when keeping opcode/mask, operand order, bundling class, and reservation class aligned.
- Small mismatches between `simple/double/triple` variants could silently break immediate extension handling or scheduling metadata.
- Reservation-table correctness matters beyond assembly syntax: wrong `AUXR/AUXW/CR*` usage or wrong bundling class could affect hazard/scheduler modeling.
- Because this is only a chunk, instruction coverage and enum definitions are incomplete here; any study should verify the surrounding enum/order contracts before changing table indices.

Study notes:
- Read `kvx_kv3_v1_core_info` as the top-level anchor, then trace one instruction family across its simple/double/triple entries to understand the generator pattern.
- The operand naming convention is informative: `signed10`, `upper27_lower10`, `extend27_*`, `offset27`, `pcrel17/27`, `byteshift`, `rounding`, `silent`, etc. encode both syntax and bit-layout strategy.
- A good verification tactic is to compare one mnemonic family across units, for example `addd/addw`, `acswapd/acswapw`, `faddd/faddw`, or `dot2*`, since they expose the consistent schema used throughout this file.
