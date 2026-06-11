# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/tc_flower_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/tc_flower_scale.sh`
- Purpose: Spectrum-1 fixed-target wrapper for flower-rule scale tests.
- Key symbols/config: `tc_flower_get_target()` hardcodes `5631`, with comments deriving it from `6144` theoretical max minus one `18-byte MC router rule` bank (`512`) and one ACL catch-all.
- Dependencies / study notes / risks: sources `../tc_flower_scale.sh`; unlike Spectrum-2, this does not consult live counters/resources, so it encodes architecture knowledge directly in comments.
