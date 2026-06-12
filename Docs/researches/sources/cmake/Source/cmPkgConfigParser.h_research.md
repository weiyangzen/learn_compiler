# Research: sources/cmake/Source/cmPkgConfigParser.h

- Purpose: Declares the low-level `.pc` parser wrapper that converts llpkgc callbacks into structured pkg-config entries.
- Important APIs/data structures: `cmPkgConfigValueElement` marks literal versus variable segments; `cmPkgConfigEntry` marks keyword/variable entries with a key plus segmented value; `cmPkgConfigParser` privately derives from `llpkgc_t`, stores parser settings, span pointers, and parsed `Data_`.
- Control flow: Callers instantiate the parser, feed buffers through `Parse`/`Finish`, and then read the accumulated `Data()` vector for a resolver stage.
- Dependencies: Built directly on `cmllpkgc/llpkgc.h` and `cm::string_view`, with no ownership copies of source text inside the parsed segments.
- Integration points: Feeds `cmPkgConfigResolver`, which interprets the entry vector into variables, keywords, dependency lists, and compiler/linker flags.
- Risks: Parsed spans are string views into caller-owned buffers, so buffer lifetime must outlive resolver use; changes to llpkgc callback ordering would directly affect entry assembly.
- Test/build signals: Parser tests should validate keyword versus variable lines, segmented literal/variable values, incremental parse calls, and buffer-lifetime assumptions.
