# Research: sources/bpf-next/drivers/crypto/qce/common.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/common.h`
- Purpose: common flags, size constants, and algorithm template definition shared across all QCE subdrivers.
- Important symbols: algorithm/mode bits `QCE_ALG_*`, `QCE_HASH_*`, `QCE_MODE_*`, direction bits `QCE_ENCRYPT/DECRYPT`, helper predicates `IS_*`, and `struct qce_alg_template` storing registration metadata and backpointer to `qce_device`.
- Dependencies/integration: included nearly everywhere in `qce/`; drives both software decisions and register encoding.
- Risks/study notes: `QCE_MODE_MASK` spans bits 8..12, so callers relying on exact mode equality must mask properly; `digest_size` in `qce_alg_template` is `const`, implying initialization only at allocation time.
