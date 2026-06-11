# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-warn-meaningless-header-fields.cpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-warn-meaningless-header-fields.cpp`
Traverses packet/event header field classes and warns about fields that carry no recognized meaning and no mapped clock class. `warn_meaningless_fields()` treats floats/strings as always meaningless in these scopes, integer-like fields as meaningful only when tagged or clock-mapped, and recurses through compounds while exempting arrays already marked with a meaning. Integration role is diagnostics rather than validation; risk is noise for unconventional-but-benign header layouts, especially because the warning policy is heuristic and untranslated-only.
