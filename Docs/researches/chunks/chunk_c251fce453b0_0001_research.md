# Chunk Research: chunk_c251fce453b0_0001

Source path: `sources/cmake/Utilities/cmexpat/lib/xmlparse.c`
Line range: 1-7410

## Scope

This chunk covers the beginning and majority of Expat's `xmlparse.c`: compile-time feature validation, parser-private data structures, the public parser construction/configuration/parsing API, memory and amplification tracking, the main prolog/content/CDATA/epilog processors, internal entity expansion, attribute normalization, namespace binding, declaration handling, and external entity parser setup. The chunk ends at the start of `setContext`, so DTD/hash/string-pool implementation details are only visible through declarations and call sites here.

## APIs and Entry Points

Public Expat API functions implemented in this chunk include:

- Parser creation and reset: `XML_ParserCreate`, `XML_ParserCreateNS`, `XML_ParserCreate_MM`, `XML_ExternalEntityParserCreate`, `XML_ParserReset`, `XML_ParserFree`.
- Parser options: `XML_SetEncoding`, `XML_UseParserAsHandlerArg`, `XML_UseForeignDTD`, `XML_SetReturnNSTriplet`, `XML_SetUserData`, `XML_SetBase`, `XML_SetParamEntityParsing`, `XML_SetHashSalt`, `XML_SetReparseDeferralEnabled`, billion-laughs and allocation tracker setters under `XML_GE == 1`.
- Handler registration: element, character data, PI, comment, CDATA, default, doctype, entity, notation, namespace, skipped entity, unknown encoding, element declaration, attlist declaration, entity declaration, and XML declaration handlers.
- Parsing and buffers: `XML_Parse`, `XML_ParseBuffer`, `XML_GetBuffer`, `XML_StopParser`, `XML_ResumeParser`, `XML_GetParsingStatus`.
- Introspection and memory helpers: `XML_GetErrorCode`, byte/line/column/context accessors, `XML_FreeContentModel`, `XML_MemMalloc`, `XML_MemRealloc`, `XML_MemFree`, `XML_DefaultCurrent`, `XML_ErrorString`, `XML_ExpatVersion`, `XML_ExpatVersionInfo`, `XML_GetFeatureList`.

Private processors and helpers declared or implemented in this range include `prologInitProcessor`, `prologProcessor`, `contentProcessor`, `externalEntityInitProcessor*`, `externalEntityContentProcessor`, `cdataSectionProcessor`, `ignoreSectionProcessor` under `XML_DTD`, `externalParEntProcessor`, `entityValueProcessor`, `epilogProcessor`, `internalEntityProcessor`, `errorProcessor`, `doProlog`, `doContent`, `doCdataSection`, `doIgnoreSection`, `storeAtts`, `addBinding`, `storeAttributeValue`, `appendAttributeValue`, `storeEntityValue` or `storeSelfEntityValue`, `processEntity`, `getContext`, and the first lines of `setContext`.

## Control Flow

Parser lifecycle starts in `parserCreate`. It selects the memory suite, allocates `XML_ParserStruct`, initializes allocation tracking for root or child parsers, allocates core arrays and data buffers, creates or shares a `DTD`, initializes pools, calls `parserInit`, and configures namespace-aware internal encoding when `nameSep` is provided. `XML_ExternalEntityParserCreate` snapshots selected parent parser fields, creates a child parser sharing or copying DTD state depending on context and `XML_DTD`, restores handlers and options, then switches the child processor to either external general entity initialization or external parameter entity initialization.

Parsing flows through `XML_Parse` or `XML_ParseBuffer`. Both validate parser state, start root parsing once via `startParsing`, mark `finalBuffer`, update byte counters, then call `callProcessor`. `callProcessor` is the central dispatcher: it applies the reparse deferral heuristic for incomplete tokens, calls `parser->m_processor` in a loop, and honors `m_reenter` for internal entity processing without unbounded C recursion. Successful processing updates line/column state and preserves leftover bytes in the parse buffer as needed.

The initial processor sequence is `prologInitProcessor` -> `initializeEncoding` -> `prologProcessor` -> `doProlog`. `doProlog` uses `XmlPrologTok` and `XmlTokenRole` to drive XML declaration, doctype, DTD declaration, external subset, element declaration, attlist, entity, notation, parameter entity, and transition-to-content behavior. On `XML_ROLE_INSTANCE_START`, it switches to `contentProcessor`.

`contentProcessor` delegates to `doContent`, which tokenizes document content using `XmlContentTok`. It handles entity references, start tags, empty elements, end tags, character references, data, CDATA open, PI, comments, and error tokens. Start and empty tags call `storeAtts`, which normalizes attributes, applies defaults, validates namespace declarations, expands namespace-qualified names, detects duplicate attributes, and prepares the application-facing `m_atts` array. End tags validate raw-name matching against `m_tagStack`, invoke the end-element handler, unwind namespace bindings, and switch to `epilogProcessor` when the document element closes.

CDATA and ignore sections are stateful sub-processors. `doCdataSection` may return with `startPtr == NULL` for an incomplete section and install `cdataSectionProcessor`; when the section closes it restores either content or external entity content processing. `doIgnoreSection` does the equivalent for DTD ignore sections under `XML_DTD`, restoring `prologProcessor`.

Internal entity expansion is converted from recursive processing into an explicit linked-list stack. `processEntity` opens an `OPEN_INTERNAL_ENTITY`, records the current tag level, sets entity state, and triggers re-entry for content/prolog entities. `internalEntityProcessor` processes entity text through `doProlog` for parameter entities or `doContent` for general entities, tracks partial progress for suspension/re-entry, then closes entities in LIFO order only after nested entities have completed.

Attribute and entity-value expansion use similar explicit stacks (`m_openAttributeEntities`, `m_openValueEntities`). `storeAttributeValue` and `callStoreEntityValue` loop until there are no open nested entities, while `appendAttributeValue` and `storeEntityValue` tokenize individual ranges and may call `processEntity` for nested internal entities.

## State and Data Structures

`XML_ParserStruct` is the central mutable state. Important groups in this chunk are:

- Buffer state: `m_buffer`, `m_bufferPtr`, `m_bufferEnd`, `m_bufferLim`, `m_parseEndByteIndex`, `m_parseEndPtr`, `m_partialTokenBytesBefore`, `m_lastBufferRequestSize`, and `m_reparseDeferralEnabled`.
- Handler state: many callback pointers plus `m_userData`, `m_handlerArg`, and `m_externalEntityRefHandlerArg`.
- Encoding/tokenizer state: `m_encoding`, `m_initEncoding`, `m_internalEncoding`, `m_protocolEncodingName`, unknown encoding callback data, and `m_prologState`.
- Event/error state: `m_errorCode`, `m_eventPtr`, `m_eventEndPtr`, `m_positionPtr`, `m_position`, and `m_parsingStatus`.
- Element/namespace state: `m_tagLevel`, `m_tagStack`, `m_freeTagList`, `m_inheritedBindings`, `m_freeBindingList`, `m_ns`, `m_ns_triplets`, `m_namespaceSeparator`, `m_nsAtts`, version/power fields, and `m_atts`.
- DTD/declaration state: `m_dtd`, current doctype/declaration fields, `m_declEntity`, `m_declElementType`, `m_declAttributeId`, attribute type flags, base URI, and parameter entity options under `XML_DTD`.
- Entity processing state: three open/free lists for internal content entities, attribute entities, and entity-value entities.
- Security/accounting state under `XML_GE == 1`: direct/indirect byte accounting, allocation tracking, entity depth/open counters, and debug levels.

Private structures introduced here include hash table wrappers (`HASH_TABLE`, `HASH_TABLE_ITER`), namespace `BINDING`/`PREFIX`, element `TAG` and `TAG_NAME`, DTD storage (`DTD`, `ENTITY`, `ELEMENT_TYPE`, `ATTRIBUTE_ID`, `DEFAULT_ATTRIBUTE`), string pools (`STRING_POOL`, `BLOCK`), content model scaffolding, `OPEN_INTERNAL_ENTITY`, and allocation/accounting trackers.

DTD state is split between persistent pools/tables and transient declaration fields. `dtd->keepProcessing`, `hasParamEntityRefs`, `standalone`, `paramEntityRead`, `defaultPrefix`, and content-model scaffolding heavily influence `doProlog`, entity lookup, default attribute definition, and whether skipped/undeclared entities are fatal.

## Dependencies

This chunk depends directly on local Expat headers and tokenizer/role APIs:

- `expat_config.h`, `winconfig.h`, `ascii.h`, `expat.h`, `siphash.h`, `internal.h`, `xmltok.h`, and `xmlrole.h`.
- Tokenizer functions/macros such as `XmlContentTok`, `XmlPrologTok`, `XmlCdataSectionTok`, `XmlIgnoreSectionTok`, `XmlAttributeValueTok`, `XmlEntityValueTok`, `XmlGetAttributes`, `XmlNameLength`, `XmlConvert`, `XmlEncode`, `XmlInitEncoding`, `XmlInitEncodingNS`, `XmlParseXmlDecl`, `XmlTokenRole`, and `XmlUpdatePosition`.
- Hashing via `siphash.h` for randomized namespace attribute duplicate detection and hash table use via later `lookup`/table helper implementations.
- Platform entropy APIs guarded by build macros: `getrandom`/`syscall(SYS_getrandom)`, `/dev/urandom`, `arc4random_buf`, `arc4random`, `rand_s`, `gettimeofday`, and `getpid`.
- Standard C/runtime functions: memory, string, assert, errno, integer limits, math `isnan`, and stdio debugging.

Several helper implementations are only prototyped in this chunk and are resolved later in the file: `dtdCreate`, `dtdReset`, `dtdDestroy`, `dtdCopy`, `copyEntityTable`, hash table helpers, string-pool helpers, content scaffold/model builders, `getElementType`, `copyString`, accounting reports, entity tracking, `getRootParserOf`, and `getDebugLevel`.

## Security and Robustness Notes

The file has multiple hardening layers visible in this chunk:

- Compile-time feature checks reject invalid `XML_GE`, incompatible `XML_DTD`/`XML_GE`, negative `XML_CONTEXT_BYTES`, and builds without an accepted entropy source unless `XML_POOR_ENTROPY` is explicit.
- Hash salt generation prefers strong platform entropy and falls back to time/PID only when configured paths fail or are unavailable. The salt feeds SipHash-based tables and namespace duplicate detection.
- Allocation tracking under `XML_GE == 1` wraps parser-internal allocations with size headers, detects integer overflow, reports debug stats, and can reject heap amplification beyond configured limits.
- Input/entity accounting calls `accountingDiffTolerated` throughout prolog, content, CDATA, ignore section, entity, and attribute value processing to enforce amplification protection.
- Buffer growth, attribute growth, namespace table growth, content model growth, and string buffer expansion all contain explicit integer overflow checks before allocation or shifting.
- Reparse deferral avoids repeatedly scanning incomplete tokens in streaming parse mode, with `m_partialTokenBytesBefore` and available-buffer heuristics.
- Internal entity processing avoids direct recursive C calls by using open-entity lists and `m_reenter`, reducing stack-depth risk for nested entities.
- Namespace binding rejects illegal reserved prefix/URI combinations, disallows undeclaring non-default prefixes, and rejects namespace separator ambiguity when the separator is not an RFC 3986 URI character.

## Risks and Fragile Areas

- `XML_ParserStruct` has broad mutable state, and many public setters silently return when `parser == NULL`; behavioral differences between "silent no-op", `XML_STATUS_ERROR`, and `XML_Error` return values must be preserved for API compatibility.
- `parserCreate` has delicate ownership rules for root parsers, external entity parsers, shared DTDs, custom memory suites, and allocation-tracked parser struct memory. The `XML_DTD` path intentionally prevents child PE parsers from destroying shared DTD state.
- Some public memory APIs deliberately bypass allocation tracking (`XML_MemMalloc`, parser input buffer allocation, content model allocation). Changing those paths could break ABI expectations or application ownership assumptions.
- `storeAtts` uses `attId->name[-1]` as a temporary duplicate/specified flag and must clear flags on all non-error completion paths. Error paths before cleanup can leave state only if parsing aborts; retry/reset behavior depends on later DTD cleanup.
- Namespace expansion mutates/reuses binding URI buffers and updates open tag names pointing into those buffers. This is efficient but sensitive to pointer aliasing and realloc updates.
- Re-entry and suspension semantics are subtle: processors often return `XML_ERROR_NONE` with `nextPtr` set so `callProcessor` can re-enter or the caller can resume later. Incorrect `m_reenter`, `m_processor`, or `m_parsingStatus` updates can cause missed tokens, duplicate callbacks, or unexpected abort errors.
- Entity expansion maintains separate stacks for content, attributes, and entity values. Each stack uses `entity->open`, `hasMore`, and `processed`; cross-use of an `ENTITY` through multiple paths is guarded but remains a high-risk area for recursion, async entity, and suspension bugs.
- `doProlog` is a very large role switch that couples DTD state, external entity callbacks, declaration callbacks, default handler suppression, and content-model scaffolding. Small changes can affect handler ordering and `eventPtr`/`eventEndPtr` diagnostics.
- Many code paths are conditionally compiled under `XML_DTD`, `XML_GE`, `XML_NS`, `XML_ATTR_INFO`, `XML_UNICODE`, and `XML_CONTEXT_BYTES`; behavior and even available APIs vary by build configuration.

## Unresolved Cross-Chunk References

- `setContext` begins at line 7404 and continues beyond this chunk. Its full parsing of external entity context strings, namespace binding restoration, and open entity reconstruction must be reviewed in the next chunk.
- DTD lifecycle and copy behavior (`dtdCreate`, `dtdReset`, `dtdDestroy`, `dtdCopy`, `copyEntityTable`) are only called here; their allocation, sharing, and reset details are later in the file.
- Hash table semantics (`lookup`, `hashTable*`, `copy_salt_to_sipkey`, `keylen`) are needed to fully evaluate collision resistance, ownership of interned names, and `name[-1]` storage assumptions.
- String-pool allocation and lifetime (`poolInit`, `poolGrow`, `poolAppend`, `poolStoreString`, `poolCopyString`, `poolFinish`, `poolDiscard`, `poolClear`, `poolDestroy`) are central to almost every function here but implemented after this chunk.
- Content model scaffold helpers (`nextScaffoldPart`, `build_model`) determine whether `doProlog`'s element declaration handling produces correct `XML_Content` trees and frees/reuses scaffold memory safely.
- `getElementType`, `copyString`, `normalizePublicId`, and line-ending normalization callers continue to rely on helper behavior outside this slice.
- Accounting/entity debug helpers (`accountingGetCurrentAmplification`, `accountingReportStats`, `accountingOnAbort`, `accountingReportDiff`, `accountingDiffTolerated`, `entityTracking*`, `getRootParserOf`, `getDebugLevel`) are declared here and called extensively, but their policies and side effects are resolved later.
