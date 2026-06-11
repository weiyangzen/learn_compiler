# Research: sources/bpf-next/include/crypto/serpent.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/serpent.h`
Public Serpent cipher constants, expanded-key context, and key/block primitive prototypes. Integration role is shared common definitions for Serpent implementations. Study note: `SERPENT_MIN_KEY_SIZE` is `0`, so actual key validation behavior lives in `serpent_setkey()` rather than the constants alone.
