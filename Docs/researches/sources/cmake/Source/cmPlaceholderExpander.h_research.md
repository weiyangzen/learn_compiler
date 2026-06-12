# Research: sources/cmake/Source/cmPlaceholderExpander.h

- Purpose: Declares a tiny template-method base class for expanding `<VARIABLE>` placeholders inside strings.
- Important APIs/data structures: `ExpandVariables(std::string&)` is the concrete driver and subclasses implement `ExpandVariable(std::string const&)`.
- Control flow: Callers hand a mutable string to `ExpandVariables`; for each recognized placeholder the base class delegates lookup/substitution to the subclass hook.
- Dependencies: Only standard strings are needed in the interface.
- Integration points: Intended for rule/message/template expansion where variable lookup policy differs but placeholder scanning stays shared.
- Risks: The API mutates the input string in place and leaves variable-resolution semantics entirely to subclasses, so empty-string substitutions and unknown-variable policy are easy sources of inconsistency.
- Test/build signals: Tests should be subclass-based and cover valid placeholders, malformed delimiters, and empty replacement handling.
