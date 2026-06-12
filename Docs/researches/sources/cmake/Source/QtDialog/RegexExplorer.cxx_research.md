# Research: sources/cmake/Source/QtDialog/RegexExplorer.cxx

## Purpose
Implements a diagnostic dialog for experimenting with `cmsys::RegularExpression` behavior inside `cmake-gui`.

## Important APIs/Data Structures
- Holds `cmsys::RegularExpression m_regexParser`, current input text, current regex, and match-state flag.
- Main slots are `on_regularExpression_textChanged`, `on_inputText_textChanged`, `on_matchNumber_currentIndexChanged`, and `on_matchAll_toggled`.
- Helpers `setStatusColor`, `clearMatch`, and `stripEscapes` support feedback and input preprocessing.

## Control Flow
On regex changes, the dialog converts the Qt string to `std::string`, interprets escape sequences like `\t` and `\n`, compiles the regex, updates validation color, and re-runs the text match. Input changes either perform a single match or iterate all matches when “match all” is enabled, then update group-0 and submatch displays. Invalid patterns or failed matches clear the result panes.

## Dependencies
- Uses `cmsys::RegularExpression` and `cmsys/String.h` plus Qt dialog widgets.

## Integration Points
Opened from `CMakeSetupDialog` through the Tools menu as a developer/debugging aid, not as part of configure/generate.

## Risks
It intentionally reflects `cmsys::RegularExpression` semantics, which differ from Qt regex behavior; that is useful but potentially confusing. Match-all handling aborts on empty-string matches to avoid infinite loops.

## Test/Build Signals
Built into `CMakeGUILib`. Simple GUI checks should cover valid/invalid regexes, escape handling, capture-group display, and repeated matching.
