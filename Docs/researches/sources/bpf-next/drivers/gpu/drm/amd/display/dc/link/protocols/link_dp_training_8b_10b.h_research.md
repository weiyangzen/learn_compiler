# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_8b_10b.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_8b_10b.h`
- Purpose: public interface for the standard 8b/10b training implementation.
- Key symbols/config: `LINK_TRAINING_MAX_CR_RETRY` = 100 and `LINK_TRAINING_MAX_RETRY_COUNT` = 5 bound training loops; prototypes expose settings selection, LTTPR mode decision, CR/EQ subphases, and full training.
- Dependencies: includes only `link_dp_training.h`; concrete helpers live in the `.c`.
- Integration/risk/study notes: this header defines the retry policy consumed by multiple implementations, including vendor-specialized training files, so changes here alter cross-file behavior.
