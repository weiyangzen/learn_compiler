# Research: sources/binutils-gdb/gprofng/src/SAXParserFactory.h

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/SAXParserFactory.h`
- Purpose: declares the SAX parser factory abstraction.
- Important symbols:
  - `newInstance`, `newSAXParser`, `setFeature`, `getFeature`.
  - feature flags `namespaceAware` and `validating` with setters/getters.
- Dependencies: only forward declaration of `SAXParser`.
- Integration role: factory front door for XML parser creation.
- Risks:
  - `namespaceAware` and `validating` are not visibly initialized in the constructor here, so getters can be indeterminate until explicitly set.
  - Concrete implementation in this subset ignores the stored feature flags and always reports `false`.
- Study notes:
  - `DEFAULT_PROPERTY_NAME` exists for Java API parity but is not otherwise used in the visible header.
