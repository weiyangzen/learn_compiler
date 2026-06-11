# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/serdes.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/serdes.h`
- **Purpose:** SERDES register map, lane constants, PCS status bit definitions, and exported helper prototypes.
- **Key symbols:** Interrupt/status registers for 6352/6390/6393x SERDES blocks, lane IDs (`MV88E6390_PORT9_LANE*`, etc.), `mv88e6xxx_serdes_get_lane()` and `mv88e6xxx_serdes_irq_mapping()` inline dispatchers.
- **Dependencies/integration:** Public contract for `serdes.c` and PCS implementations declared as `extern const struct mv88e6xxx_pcs_ops ...`.
- **Risks:** Family-specific register spaces overlap conceptually but not numerically; inline dispatch returns `-EOPNOTSUPP`/`0` when ops are absent, so callers must distinguish “unsupported” from “no lane”.
- **Study notes:** Good reference for decoding the `status` word consumed by `mv88e6xxx_pcs_decode_state()`.
