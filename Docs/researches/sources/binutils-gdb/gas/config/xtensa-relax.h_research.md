# Research: sources/binutils-gdb/gas/config/xtensa-relax.h

Source group: `group-000207-9efb83826ef3`
Grouped report: `Docs/researches/groups/group-000207-9efb83826ef3_research.md`

## `sources/binutils-gdb/gas/config/xtensa-relax.h`
Purpose: declares the public data model for Xtensa table-driven relaxations and the small API used to build/query relax tables.

Important symbols/configuration:
- Core containers: `TransitionTable`, `TransitionList`, `TransitionRule`.
- Match side: `Precondition`, `PreconditionList`, `CmpOp`.
- Replacement side: `BuildInstr`, `BuildOp`, `InstrType`.
- Option predicates: `ReqOptionList`/`ReqOrOptionList` encode `(OR ... ) AND (OR ... )` boolean structure with per-leaf negation via `is_true`.
- `OpType` defines operand semantics across matching and rewriting: raw constants/operands, transformed operand forms (`LOW8`, `HI24S`, `F32MINUS`, `LOW16U`, `HI16U`), and synthetic entities (`LITERAL`, `FREEREG`, `LABEL`).
- `enum flix_level` and external `produce_flix` expose extra state used by rule applicability.

Dependencies:
- Depends on `xtensa-isa.h` for `xtensa_opcode` and ISA-facing types.
- Consumers must also understand GAS/Xtensa-side option evaluation semantics; the header itself only defines storage.

Integration role:
- Serves as the contract between the parser/builder in `xtensa-relax.c` and the assembler code that later selects/apply relaxations.
- Encodes enough metadata for downstream code to test operand constraints, honor option predicates, synthesize literals/labels, and build replacement instruction streams.

Risks:
- `Precondition.op_data` is an `int` while some builder-side constant paths use `unsigned`; sign/width assumptions matter for large immediates.
- The option representation is flexible, but only some option names are evaluable at table-build time; consumers must correctly handle deferred predicates in `TransitionRule.options`.
- `OpType` is effectively ABI-like inside GAS Xtensa relaxation code: adding new operand transforms requires synchronized parser, builder, and evaluator changes.

Study notes:
- `Precondition` semantics are asymmetric: `op_num` is always the source operand being checked, while `typ` decides whether `op_data` means another operand index or a constant.
- `BuildOp` is the inverse mapping: it tells the relaxer how to populate a destination operand from a constant, a source operand, a generated literal/label, or a transformed source operand.
- `transition_cmp_fn` allows callers to impose per-opcode rule ordering when tables are constructed.
