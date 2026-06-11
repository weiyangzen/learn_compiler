# Research: sources/bpf-next/tools/testing/selftests/livepatch/test-state.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test-state.sh`
- Purpose: tests livepatch-managed system state allocation, takeover, compatibility, and restoration across cumulative patches.
- Key symbols: modules `test_klp_state`, `test_klp_state2`, `test_klp_state3`; expected logs distinguish allocation, takeover, restore, and incompatibility.
- Integration role: external behavioral spec for `klp_state` migration/versioning logic.
- Risks/study notes: particularly useful for understanding replace/cumulative patch semantics because it encodes both successful takeover and compatibility rejection cases.
