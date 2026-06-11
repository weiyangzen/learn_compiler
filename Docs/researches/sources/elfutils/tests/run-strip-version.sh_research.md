# Research: sources/elfutils/tests/run-strip-version.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-strip-version.sh`
Purpose: verifies that `strip -f` preserves malformed-but-supported version note data from a specially generated s390x-linked sample. Key assertions are `elflint` on stripped and debug outputs and a golden `readelf -n debug.out` note dump containing version owners `Sliding Snow` and `Hurr durr 3.1`. Integration role is note-section preservation under strip; risk is that the expected build ID and exact note formatting are fixture-specific and tightly coupled to the sample binary.
