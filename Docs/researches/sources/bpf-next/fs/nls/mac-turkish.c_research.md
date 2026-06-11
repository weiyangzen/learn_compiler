# Research: sources/bpf-next/fs/nls/mac-turkish.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/mac-turkish.c`
Purpose: NLS codec for Apple `"macturkish"` encoding.

Important symbols/configuration: `charset2uni` contains Turkish-specific letters `Ğ/ğ`, `İ/ı`, `Ş/ş`, plus Apple private-use `U+F8A0` at byte `0xF5` and `U+F8FF` support through `pagef8`. Reverse pages include `page01` entries for Turkish Latin extensions and the usual punctuation/symbol pages.

Dependencies/integration: standard Linux NLS module shape; exposed as `.charset = "macturkish"`.

Risks: same NUL/unmapped ambiguity. Case tables are entirely `0xff`, which is especially notable for Turkish because locale-specific case handling around dotted/dotless I is subtle and this module provides no byte-level help. The private-use mapping `U+F8A0` deserves scrutiny if cross-platform interchange is expected.

Study notes: among the Mac variants here, this one mixes standard Unicode Latin extensions with a private-use codepoint. That makes it a good example of why “exact mappings only” can preserve vendor behavior but reduce interoperability.
