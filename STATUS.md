---
settings_audit: not_applicable
ecosystem_line: 1.0
localization: not_applicable
translation_en: not_applicable
translation_fr: not_applicable
mod:          Colorful Coats - Vanilla Animals Expanded! Renew (unofficial)
packageId:    nelim.colorfulcoats.vae
repo:         Rimworld-Colorful-Coats-Vanilla-Animals-Expanded-Renew
visibility:   public
detached:     yes
workflow_stage: dormant[1.0.0]
licence:      silent
port_licence: MIT (port additions only)
licence_at:   Steam description, public profile, local original files, GitHub repository search
upstream_mod_remotes: N/A
dependencies: declared
workshop_required_items: done, 2026-11-22
showcase:     complete
tested_on:    "RimWorld 1.6, kept proofs in Tests/Pickle/Evidence (Mod/ defs, patches and textures unchanged since 2026-09-11; later Mod/ commits touch About text and images only): 2026-09-28 odyssey-v2 2/2, endangered-v2 1/1, no-odyssey-v2 1/1, rare-odyssey; 2026-10-02 coats-v2 3/3, rare-plain-4; 2026-10-18 loadaudit-2 1/1 (ticket 20261017-215813-717-6411); 2026-10-23 loadaudit-3 2/2 (ticket 20261019-231033-626-9492, mod-list entry, exitReason passed); all green, English; see Docs/runs/pickle.md. Scenario G not applicable"
workshop:     3806766686 (private; item created by a 0.1.0 prepublication, 2026-09-23)
remaining:
  - 1.0.0 is published, public, watched and thanked. Older notes: git log of this file.
  - feature: optional, only if Virginie asks: railings on the shot 6 bridge (none today, "pas disqualificatif"): CATALOG-REQUEST to Cat for a railing def
  - feature: TM missions list Rimworld-Ticket-Dispatcher/docs/sessions/tm-missions-2026-11-12.md (items 0 to 39; 34 superseded by 34c, 36d NOT yet, 39 Steam change notes in BBCode with a [list], read the dry-run note before publish, post nothing), sent 2026-11-17, not yet read or applied
  - feature: compatibility test with Animal Variety Coats 1511926373 (Virginie, 2026-11-13): static check found 0 overlapping defNames (it patches 34 vanilla kinds, this mod 40 AEXP_*); a Pickle scenario with both mods would settle runtime texture clash; AVC is in no dep map: ask NPT for the step or map, tell PiI the Workshop id stays protected
  - unverified: 1.7 diagnostic (AUDIT.md, Passe 1.7), English, six tickets filed 2026-10-19, results read 2026-10-25 and 2026-11-02: no-odyssey 2/2 (2 loadaudit skipped, map lacks LoadAudit, not a 1.7 defect), with-odyssey 1/1, endangered 1/1, coats 5/5, loadaudit 2/2 green (20261027-195906-491-2500); rare-plain RED twice (Log.Error "Grammar unresolvable. Root 'r_ritualName'", vanilla Ideology festival namer, reproducible, cause on 1.7 not proven), parked in Tests/Pickle/Parked/17-rare-plain-2 with RELEASE.md; next: find why the namer fails on the 1.7 map (ask NPT if a step or map is at fault), replay alone; tested_1_7 stays absent until rare-plain is green or judged not a mod defect; no <li>1.7</li> before a green run; greens kept in Tests/Pickle/Evidence/17-*
  - done 2026-12-28 (14.a, on 821581d, English, azure, played by Sylve on the owner's word relayed by Luciole): the six non-regression tickets of 2026-11-22 replayed as azure copies, 15 scenarios of 15 green, 0 skipped: no-odyssey 2, odyssey 2, endangered 3, coats 5, rare-tiger-plain 1, loadaudit 2 (evidence Tests/Pickle/Evidence/nr-*); the six original auto tickets cancelled. The 1.7 diagnostic (rare-plain red) stays open, see its line.
  - decided 2026-10-02 (Virginie): manual scenario G is not applicable, as in the other Colorful Coats ports; existing animals recolour on adding the mod and revert on removing it. Recorded in TEST_SCENARIOS.md
code_review_sha: 2f56f54a0f0f6cc514ba60b8554e199caccb0546
thanks_drafted_line: 1.0
publication_changelog_review_sha: 2f56f54a0f0f6cc514ba60b8554e199caccb0546
gallery_validated_sha: 6665bc979d2df0498c6dc1b3ffaeda29ea053069  # 2026-11-22 oui de Virginie
echo_review_sha: 4a76d0ecb24fbda2e516e354926b4d48edcfd72d
preview_source_decision: redo, 2026-11-22
social_preview_sha256: f572fb92629ffb78bf540a3972b46e944427930a5bc286b489850b61a41b67ea
session:      local_c65c6b29-02cc-4259-aea8-4a072cdc5267
updated:      2026-12-28 replays 14.a..14.j and 14.c..14.e: stage dormant[1.0.0], owner yes relayed by Luciole; nothing to remove from the WSL cache. Before: 2026-11-22 (audit replay postOnSteam.. typed by Virginie: stage runNoRegression, first open 14.a; 1.0.0 sent, run 45073534104; gallery validated; gallery redo 2, 6, 9 accepted, ticket 6164 3/3; NPT sync 2026-11-22: only Miel and Soren roster steps added, not used here; protocols read d34b4b84)
protocols_read_sha: 147431fa3da44f45d56a9125c9b3519fff7a3e88
---

# Colorful Coats - Vanilla Animals Expanded! Renew — status

Read by sweep across every mod, not by asking each thread in turn. Lives at root, never inside `Mod/`, so Steam never receives it. Dropped here by sweep of 2026-09-12, held since by this mod's thread, which updates it in commit that changes what it describes.

Vocabulary: `licence` open | silent | alive | forbidden | original; `remaining` feature | defect | unverified; `dependencies` declared | to check | none. State chain and criteria live in `../AUDIT.md`.

## Gallery table (2026-11-22)

`Art/Gallery/` holds `0-preview.png`, `1-kangaroos` (accepted 2026-10-12) and the subtitled shots 2 to 10 (2, 6, 9 retaken 2026-11-22, ticket 6164) (2 poodles, 3 red pandas, 4 Bengal cats, 5 giants, 6 hunters, 7 waterside, 8 barn yard, 9 dogs, 10 cats; lines in `PUBLICATION.md`); originals without subtitle in `Art/Gallery-clean/`. All accepted by the session (rule 2026-11-19: Virginie validates no image). Details in `remaining` and the shotlist below.

## Ecosystem

Refresh 2026-11-17 (PiI, report commit f27686d, now with the `ecosystem-links` block: parent VAE 2871933948, linked: original 2398446130, Animal Variety Coats 1511926373, Colorful Coats Cats and Dogs, Megafauna, Dodos, Vanilla Textures Expanded). Animal Variety Coats static check: it patches 34 vanilla PawnKindDefs, this mod 40 AEXP_* kinds, overlap 0 defNames; runtime texture clash not tested, a Pickle run with both loaded would settle it (feature item in `remaining`). No translation of the original found, so nothing to add at `localize`. VAE translations (PiI 2026-11-17, report commit 4695712): zh pack 2035865333 (leafzxg, upd 2026-11-13, page forbids reposting and AI training, not integrable) and Russian Language Pack 2947390965 (Mewn Goddess, upd 2026-11-04, no readable licence, ask the author); both translate VAE defs, which this mod does not own, so nothing to integrate here (no text of its own, localization not_applicable); information only. Original kept as linked by PiI, not parent: tell PiI if the original should be the parent.

PiI 2026-11-13 (`../docs/inventory/ecosystem-steam/ColorfulCoatsVAERenew.md`): original 2398446130 (`purpleyam.colorfulcoats.vaewildlife`, dead for 1.6), no duplicate or fork, siblings of the series all dead for 1.6, only live neighbour Animal Variety Coats 1511926373. Nothing subscribed.

## NSB

Synced eleven times since 2026-11-06 (`sync-nsb-npt`; latest 2026-11-20, NPT part only: two new ScreenshotStudio lighting steps, sun ceiling and lamp glow, none used by this mod, none renamed or removed; NSB unchanged since 2026-11-19). State: nothing the mod uses was renamed or removed; every place of the shotlist is validated in `VALIDE.md` with a frame (ours differ on purpose: close zooms); no NSB animal is one this mod recolours (Tama is `akaNEKO_N_Forest_Cat`, Let's Have a Cat!); Nelim is the only colonist, her look unchanged (skin, hair `Roo_HD_Hair_Highpony`, `Face_Love`, `Body_Heart`). NPT steps added since 2026-11-07 serve other mods or a cleaner capture (decor burns, bars hidden, plant pot, mouth framing); none is renamed or removed where a scenario calls it. Rules 1 to 5 of the skill stand, no owner question open.

Places read: 2026-11-15
Tribe read: 2026-11-22
Steps read: 2026-11-22

| Place | Shots that use it | Changes made for the gallery |
|---|---|---|
| `flower-garden` (154, 110) | 1 kangaroos (accepted capture) | none |
| `hut` (141, 72) | 2 poodles, 10 cats | shot 2: the incense burner RLE_Kouro is hidden by the Sanctuary hide step |
| `cloister` (178, 128) | 3 red pandas | none |
| `ritual-hall` (206, 117) | 4 Bengal cats | none |
| `statue-garden` (155, 99) | 5 giants | StageDecor props |
| `river-bridge` (135, 124) | 6 hunters | StageDecor props |
| `water-garden` (167, 173) | 7 waterside | StageDecor props |
| `barn` (196, 237) | 8 barn yard | yard decor, hay, kibble pile at (196, 238) |
| `terrace` (196, 123) | 9 dogs | StageDecor props |

Colonist: Nelim (NSB), shots 2 to 10 (not 1). Daily dress `LTS_Tunika` emerald `#1F7A5C`, gold earrings `Apparel_PAESmallEarrings`, white `Apparel_Pants` worn before the tunic (`Nelim is undressed` strips the fixture trousers), hair `Roo_HD_Hair_Highpony`, no hat, smile by `face kit "smile"` (validated by Virginie 2026-11-06 for this mod, scenes 2 to 4, default mouth `MouthLipsSmirk`). No property of hers changed otherwise.

Domestic animals outside NSB, validated by Virginie 2026-11-06 ("ils font partie du mod, c'est ça ? donc j'accepte" and "2. oui"): poodles, Bengal cat, Chihuahua, Great Dane, Rottweiler, Shih Tzu, British Shorthair, Maine Coon, Munchkin, Norwegian Forest Cat (`AEXP_CatNorwegianForest`), Persian, Siamese, Somali, Sphynx. Wild animals are decor.

## Dependencies (4.g, 2026-11-17, revision 7a517f1)

Hard: `VanillaExpanded.VanillaAnimalsExpanded` (Workshop 2871933948, `modDependencies` with `steamWorkshopUrl`). Order: `loadAfter` VAE, `VanillaExpanded.VAEEndAndExt` (Endangered), `VanillaExpanded.VAECD` (Cats and Dogs). Incompatible: `purpleyam.colorfulcoats.vaewildlife`, `purpleyam.colorfulcoats.vaecatsdogs`. Optional compat (`Mod/About/OptionalCompat.xml`, 7 declared, `Check-OptionalCompat.ps1` OK 2026-11-17): VAE biome packs VAEAS, VAEAU, VAEBF, VAEIS, VAET, VAETF, VAETR, kind patch; VAE Desert noted without packageId. DLC: Odyssey is not required; a fourth patch file is keyed on Ludeon's five animals existing. No Harmony, no assembly. Workshop "Required items": `done, 2026-11-22` (owner decision 2026-11-10, set by hand at `writeReleaseDocs` step 12 or `publish`). Older detail: git history.

## Settings audit (5.g)

`settings_audit: not_applicable`. The only behaviour is authored alternate coats and per-species chances applied to PawnKindDefs at load; no promised player setting, no empty page or shortcut. Older record: git history (2026-09-13, 2026-09-28).

## Translation audit (6.h)

`localization`, `translation_en`, `translation_fr`: `not_applicable`. The mod adds no player-facing text: all `//value` leaves of the four patch files are selectors, flags or guard names. `TRANSLATION_REVIEW.md` regenerated at 7a517f1 says so. Older record: git history (2026-09-13).
