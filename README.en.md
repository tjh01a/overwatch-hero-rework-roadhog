# Overwatch Hero Rework Plan · Roadhog

[简体中文](README.md) ｜ **English**

![Cover: Overwatch Hero Rework Plan · Roadhog](images/cover.png)

> Status: ✍️ First draft　｜　Data baseline: Patch 2026-12-18 (Season 6 "Chasing Shadows")　｜　Last updated: 2026-12-20
>
> Data file [data/live-kit-2026-12-18.json](data/live-kit-2026-12-18.json) · Patch history [sources.md](sources.md) · Data & image conventions [docs/data-conventions.md](docs/data-conventions.md)
>
> This repository covers **one hero only: Roadhog**. Rework plans for other heroes will each get their own repository.

---

## 0. At a Glance

- **Direction in one sentence**: Give Roadhog **mobility** and **team utility**, plus a **stronger ultimate** — the ultimate throws the hook first, and a hooked enemy becomes **linked** to Roadhog (up to 20 m, cannot escape or use movement abilities); Trash Compactor keeps its live mechanic, and 50% of the absorbed damage becomes a healing aura that continuously heals Roadhog and nearby allies; two new perks: "Blast Round" and "Rock Climber".
- **Core changes**: 2 reworked abilities (Whole Hog, Trash Compactor) + 2 replaced perks (Blast Round, Rock Climber).
- **Target experience**: (To be filled in: what should feel great for Roadhog players, and what should feel fair to opponents)

| Ability | Live in one line | After rework in one line | Change type |
| --- | --- | --- | --- |
| Scrap Gun (Primary Fire) | Two-burst shotgun, 86 damage per shot | Unchanged | Kept |
| Trash Compactor (Secondary Fire) | Absorbs enemy projectiles and compacts them into a scrap bomb | Keeps the live mechanic (absorbs projectiles, compacts a scrap bomb); 50% of absorbed damage becomes a **healing aura** that continuously heals Roadhog and nearby allies while the ability is active (reusing the "Hogdrogen Exposure" mechanic, with the same aura radius), lasting 0–2 s with linear healing | Reworked |
| Chain Hook | 6s cooldown, pulls the target to 4.5 m in front | Base ability unchanged; new perk "Rock Climber" lets it hook walls to pull Roadhog himself | Kept + perk extension |
| Take a Breather | 35% damage reduction, heals 350 HP over ~3s | Unchanged; using it while linked does not break the chain | Kept |
| Whole Hog (Ultimate) | Deals damage and knocks back enemies in front | Throws the chain with the left hand (Chain Hook animation) while loading scrap, then opens Whole Hog: a hooked enemy is **linked** to Roadhog (up to 20 m, cannot escape, cannot use movement abilities); on a successful link, Chain Hook is greyed out and locked — if the hook misses, it stays usable as usual; using Take a Breather / Trash Compactor while linked does not break the chain | Reworked |
| Perks | Scrap Hook / Here, Piggy Piggy / Hogdrogen Exposure / Toxic Exhaust | Scrap Hook / Blast Round / Hogdrogen Exposure / Rock Climber | 2 replaced |

---

## 1. How I Understand Roadhog

### 1.1 Official Positioning and My View

- Official balancing of Roadhog has always been "add flour when it's too watery, add water when it's too doughy": numbers go up and down, **the mechanics never change, and he never becomes viable**.
- Roadhog's identity comes down to two things:
  1. **Hook into one-shot kill** (Chain Hook);
  2. **"Drinking" (Take a Breather): damage reduction + healing**.
- Version background: on 2026-10-07 Blizzard shipped an official Roadhog rework, then cut his numbers again on 12-08 and 12-18 (see [sources.md](sources.md)) — but the core mechanics never changed.

### 1.2 Core Gameplay Loop

1. No mobility, so the only way to reach a flank or a good angle is to **walk there behind Take a Breather's damage reduction** (taking damage on the way).
2. **Throw the hook**: hit and one-shot a target → your team wins the fight.
3. **Miss the hook** → a 6-second hook downtime → re-position, soak your supports' resources, feed the enemy ultimate charge → repeat.

> Conclusion: To get value, Roadhog has to keep hitting hooks and getting kills. **The margin for error is tiny.**

### 1.3 Compared with the Other Three "Shieldless Tanks"

| Hero | Shield / Armor | What they bring | Keyword summary |
| --- | --- | --- | --- |
| Junker Queen | No armor, just like Roadhog | Sustained self-healing; big max-HP and movement-speed boost | Mobility + healing + burst heal + team buff |
| Wrecking Ball | No shield, just like Roadhog | High mobility; temporary health; disrupting formations | Mobility + burst heal + team utility |
| Hazard | No shield, just like Roadhog (his wall doesn't count) | Extremely high mobility and damage reduction; wall | Mobility + heavy damage reduction + team utility (wall) |
| **Roadhog (reference)** | No shield, no armor | Hook one-shot + Take a Breather healing/DR | **No mobility, self-sustain only, no team utility** |

> All three peers at least check the "mobility" box and each brings team utility; Roadhog has neither, leaving only the hook-one-shot all-or-nothing gamble.

### 1.4 Core Identity I Want to Keep

- The mind-game and satisfaction of landing a hook into a kill.
- Take a Breather's "drink to trade" healing and damage reduction.

---

## 2. Live Kit Data (Patch 2026-12-18)

> Numbers come from official patch notes; sources are listed in [sources.md](sources.md). "Derived" means calculated from official values; "To verify" means uncertain — don't cite those as official data.

| Item | Live value | Notes |
| --- | --- | --- |
| Role | Tank |  |
| Base health | 600 | 2026-12-08: 650 → 600 |
| **Scrap Gun (Primary Fire)** | 2 bursts per volley; ammo 12; 86 damage per shot (center pellet 30 + outer pellets 3.5 × 16); 172 per volley (derived); crit multiplier 1.5x; spread 6°; falloff 20–35 m; projectile speed 100 m/s; reload 1.75 s | Reworked 2026-10-07; damage reduced 2026-12-08 |
| **Trash Compactor (Secondary Fire)** | Absorbs projectiles in front for 2 s; explosion damage 75–170 (25% conversion of absorbed damage); inner radius 2 m / outer radius 6 m, falloff multiplier 30%; impact damage 10 (to verify); −15% move speed while active; cooldown 13 s (5v5) | Added 2026-10-07; 2026-12-08: cooldown 11→13, max 200→170, conversion 30%→25% |
| **Chain Hook** | Cooldown 6 s (5v5) / 7 s (6v6); range 20 m, direct damage 25; pulls target to 4.5 m in front; 0.3 s stun after pull | Tweaked in the 2026-10-07 rework; range and damage provided by the author, to verify in game |
| **Take a Breather** | 35% damage reduction; resource drains 33/s, regenerates 10/s; max ~3.03 s (derived); total healing 350, ~115.5 HP/s (derived); cooldown 2 s | Nerfed twice: 2026-12-08 and 2026-12-18 |
| **Whole Hog (Ultimate)** | Ultimate cost 2,700; infinite ammo; damage per shot 112 (base) / 33.6 (max falloff); 16 pellets per shot; spread 20° (horizontal) / 2° (vertical); falloff range 20–40 m; duration 8 s; max knockback 16 m/s; projectile size 0.02 m; −25% move speed while firing; tags: Crit / Hitscan / Reload / Transform | From in-game ability panel screenshot (verified 2026-12-19), see [evidence-whole-hog-stats-01.png](images/evidence/evidence-whole-hog-stats-01.png) |
| **Minor Perks** | Scrap Hook: Chain Hook hits reload 4 ammo (2 → 4); Here, Piggy Piggy: Chain Hook cooldown reduced by 80% during Whole Hog |  |
| **Major Perks** | Hogdrogen Exposure: Take a Breather also heals nearby allies for 40% of its healing; Toxic Exhaust: enemies in front of Roadhog are slowed 30% and take 20 damage/s while Trash Compactor is active | Hogdrogen Exposure 2026-12-08: 50% → 40% |

Raw machine-readable data: [data/live-kit-2026-12-18.json](data/live-kit-2026-12-18.json)

---

## 3. Pain Points

> Evidence screenshots to be added under `images/evidence/`.

### 3.1 Pain Points When Playing Roadhog

#### Pain Point 1: No mobility, huge hitbox — paying a "toll" just to get into position

- **Who feels it**: Roadhog players
- **What happens**: Hook accuracy can be practiced, but in real games you still have to walk yourself to a flank to get a hook angle. Roadhog gets chipped down on the way and arrives at the right spot already hurt.
- **Why**: Roadhog has no mobility ability at all, his collision hitbox is far bigger than other heroes, and he has neither blue armor (out-of-combat auto-regen) nor yellow armor (damage reduction).
- **Severity**: 🔴 Core issue

#### Pain Point 2: Razor-thin margin for error — a missed hook means a 6-second vacuum

- **Who feels it**: Roadhog players / teammates
- **What happens**: The usual pattern is to walk to a good spot behind Take a Breather's DR and throw the hook: hit and kill one → you win the fight; miss → 6 seconds of hook downtime, forcing you to re-position, soak teammates' resources, feed enemy ult charge, and loop again.
- **Why**: All of Roadhog's value is bet on "keep hitting hooks and getting one-shot kills"; landing hooks is his only way to produce value.
- **Severity**: 🔴 Core issue

#### Pain Point 3: Passively soaks resources, yet may get nothing done

- **Who feels it**: Roadhog players / teammates
- **What happens**: Everyone on CN servers loves healing Roadhog — when a 1-HP Genji and a half-HP Roadhog are both in front of them, metal-rank supports still tend to heal the "Big Belly" (Roadhog). Roadhog ends up passively eating resources while possibly accomplishing nothing.
- **Why**: Without mobility, Roadhog can only tank with raw HP; support healing also naturally gravitates toward big targets.
- **Severity**: 🟠 Notable issue

### 3.2 Pain Points for Opponents Facing Roadhog

(To be added: not covered in this draft yet)

### 3.3 Pain Points in Team Play

#### Pain Point 4: The "Walking Battery" effect — the more Roadhog gets hit, the faster the enemy gets ults

- **Who feels it**: Teammates
- **What happens**: Who doesn't love charging up on pork? With Roadhog on the field, the enemy's ultimates come up fast. Your supports are busy healing the "Big Belly", and the Big Belly turns around and feeds the enemy — so the enemy's cooldown cycle is always faster than yours. Your damage players realize they are getting no healing; Roadhog finally lands a hook and gets a kill, only to turn around and find his own DPS already dead.
- **Why**: Roadhog's massive damage taken turns straight into enemy ultimate charge while also soaking up his own supports' resources — a double loss.
- **Severity**: 🔴 Core issue

#### Pain Point 5: Total mismatch with the three tank duties in 5v5

| 5v5 tank duty | What Roadhog delivers |
| --- | --- |
| Create space | No mobility, can't take position well; once the hook misses, 6 seconds of vacuum threatens no one's positioning |
| Absorb damage | The Big Belly is just feeding the enemy ult charge |
| Protect teammates | No team-oriented ability at all: no Junker Queen's Commanding Shout, no Wrecking Ball's shield sharing |

- **Who feels it**: The team / Roadhog players
- **Root cause**: Roadhog's kit makes him **high-risk, low-reward**, drags the team down as a "walking battery", offers no team utility, and fails to fulfill the tank role in the current version.
- **Severity**: 🔴 Core issue

### 3.4 Pain Points in Data and Balancing

#### Pain Point 6: All numbers, no mechanics — still never viable

- **Who feels it**: Roadhog players
- **What happens**: Recent patches keep "adding flour when it's too watery and water when it's too doughy": two straight nerfs on 2026-12-08 and 12-18 (base health 650→600, Scrap Gun damage per shot 108→86, Take a Breather total healing 400→350, etc.), while the hook-one-shot + Take a Breather mechanics stay untouched.
- **Why**: The mechanical problems — no mobility, no team utility, high risk / low reward — remain unsolved; tweaking numbers only treats the symptoms.
- **Severity**: 🔴 Core issue

#### Pain Point 7: Wide counter pool — hard-countered by many heroes

- **Who feels it**: Roadhog players
- **What happens**: Heroes such as Zenyatta, Reaper, Ana, and Mauga can all counter Roadhog fairly easily.
- **Why**: Roadhog has no mobility, no shield, and no way to adapt once his heal/DR cycle is answered; once countered, he struggles to change his approach.
- **Severity**: 🟠 Notable issue

---

## 4. Rework Goals and Principles

### 4.1 Direction (One Sentence)

Give Roadhog **mobility**, **team utility**, and a **stronger ultimate**.

### 4.2 Goals (In Priority Order)

1. **Mobility**: the ultimate's opening hook gives him a way to hold targets; the new perk "Rock Climber" lets Chain Hook pull him to walls — Roadhog no longer has to walk everywhere on foot.
2. **Team utility**: Trash Compactor keeps its live mechanic, and 50% of the absorbed enemy projectile damage becomes a healing aura that continuously heals Roadhog and nearby allies (reusing the "Hogdrogen Exposure" mechanic, with the same aura radius), so Roadhog is no longer just a "walking battery".
3. **Stronger ultimate**: Whole Hog becomes "throw hook first, then open fire"; a hooked enemy becomes **linked** to Roadhog (up to 20 m, no movement abilities), giving the ultimate a decisive target-locking tool.

### 4.3 Principles / What We Explicitly Don't Do

- **Keep the core identity**: the hook and Take a Breather remain Roadhog's signature tools.
- **Only touch what is listed above**: Scrap Gun, Chain Hook base, Take a Breather, the minor perk "Scrap Hook", and the major perk "Hogdrogen Exposure" stay at their 2026-12-18 values — no extras.
- (To be added)

---

## 5. Rework Proposal

### 5.0 Kit Comparison (Live → Reworked)

| Live kit (in-game screenshot) | Reworked kit (concept) |
| --- | --- |
| ![Live kit](images/evidence/evidence-kit-live-01.png) | ![Reworked kit](images/demo/demo-rework-kit-overview-01.png) |

> Left: the current in-game hero info page. Right: how the kit looks with the changes above applied to the ability panel. Per-ability demo images and video are in Section 6.

### 5.1 Change Summary

| Item | Live | After rework | Pain points addressed | Design rationale |
| --- | --- | --- | --- | --- |
| Whole Hog (Q) | Activates immediately, dealing damage and knockback to enemies in front | **Throws the hook first, then opens Whole Hog**: the left hand throws the chain (Left Shift animation) while loading scrap (ultimate animation); a hooked enemy becomes **linked** to Roadhog (similar to Mauga's ultimate), trapped within a 20 m radius of Roadhog and unable to use movement abilities; on a successful link, Left Shift Chain Hook is greyed out and locked — if the hook misses, it stays usable as normal; using E (Take a Breather) or Right-click (Trash Compactor) while linked **does not break the chain** | Pain points 2, 5 | Gives the ultimate an opening play to hold targets, instead of just pushing people away |
| Trash Compactor (Right-click) | Absorbs enemy projectiles and compacts them into a scrap bomb | **Keeps the live mechanic** (absorbs projectiles, compacts a scrap bomb); **50%** of absorbed damage becomes a **healing aura** that continuously heals **Roadhog and nearby allies** while the ability is active (reusing the "Hogdrogen Exposure" mechanic, **same aura radius**); lasts 0–2 s with linear healing | Pain points 4, 5 | Taking damage no longer just feeds enemy ults — it heals the team |
| Minor perk · Blast Round (new, replaces "Here, Piggy Piggy") | Here, Piggy Piggy: Chain Hook cooldown reduced by 80% during Whole Hog | After Trash Compactor absorbs damage, the scrap bomb **no longer fires automatically** — it is **stored** (**gun highlights** as the indicator) and kept until next fired; firing it costs 1 ammo like a normal shot; the **first shot** of your next primary attack (two-burst shotgun) is replaced by the scrap blast round (**knockback removed**), and the second shot is a normal shotgun blast; can combo with Left Shift Chain Hook for a one-shot kill; values reuse Trash Compactor | Pain point 2 | Live scrap bombs fire on their own with poor accuracy; storing it and firing it with your crosshair is more accurate and controllable, and adds a "hook → blast round" kill combo |
| Major perk · Rock Climber (new, replaces "Toxic Exhaust") | Toxic Exhaust: enemies in front are slowed 30% and take 20 damage/s while Trash Compactor is active | Chain Hook **hits a wall while holding Left Shift the whole time**: Roadhog moves toward the impact point at **15 m/s** (range reuses Chain Hook's 20 m, max ~1.33 s, movement reuses Widowmaker's Grappling Hook); **only while moving**, Shift's cooldown progresses **50%** faster; releasing Shift stops the pull; **hitting an enemy does not trigger the pull** (enemy hits take priority); the hook thrown by the ultimate does not count | Pain points 1, 5 | Gives Roadhog a self-sufficient mobility route: climb ledges, flank, take his own positions |
| Unchanged | Scrap Gun, Chain Hook base, Take a Breather, minor perk "Scrap Hook", major perk "Hogdrogen Exposure" | Keep 2026-12-18 values | — | — |

> Note: Once Whole Hog links an enemy, Chain Hook is locked, which makes the old minor perk "Here, Piggy Piggy" (reduces Chain Hook cooldown during Whole Hog) almost useless — so it is replaced by "Blast Round".

### 5.2 Ability-by-Ability Details

#### ① Whole Hog (Q, reworked)

- **Animation**: Roadhog throws the chain with his **left hand** (reusing the Chain Hook / Left Shift animation) while loading scrap into his gun with the same hand (the Whole Hog animation), then opens fire with Whole Hog.
- **Link**: When the hook hits an enemy, the enemy becomes **linked** to Roadhog (similar to Mauga's ultimate). The connecting chain can stretch up to **20 m**; a linked enemy **cannot use movement abilities** and can only move within a **20 m** radius centered on Roadhog — they cannot escape beyond 20 m.
- **Knockback direction**: Knockback works the same way as live Whole Hog. Against a **linked** enemy: within 20 m they are knocked **backward**; once pushed to the 20 m limit and the chain goes taut, knockback turns **left/right**.
- **Chain Hook lock rules**:
  1. If the ultimate **successfully links** an enemy → Left Shift Chain Hook is **greyed out and unusable**.
  2. If the ultimate **misses** → Chain Hook remains usable just like live Roadhog.
- **Chain-break rules**: While linked, using **E (Take a Breather)** or **Right-click (Trash Compactor)** does **not** break the chain. (Changed from the earlier "using either breaks it" — this version supersedes it.)
- **New hook stats**: The ultimate's chain hook reuses Chain Hook's **range of 20 m** and **damage of 25**.
- **Pain points addressed**: Pain point 2 (vacuum after a missed hook), pain point 5 (cannot create space).
- **What it solves**: Turns the ultimate from "pushing people away" into a fight-deciding opener that locks a target down and splits the battlefield.

#### ② Trash Compactor (Right-click, reworked)

- **What changes**: **Keeps the live ability mechanic** — absorbs enemy projectiles and compacts them into a scrap bomb. On top of that: **50%** of the absorbed damage becomes a **healing aura** that **continuously heals Roadhog and nearby allies** while the ability is active, reusing the "Hogdrogen Exposure" perk mechanic (Take a Breather also heals nearby allies for 50% of its healing), with the **same aura radius as "Hogdrogen Exposure"**.
- **Duration and numbers**: The ability lasts **0–2 s** (max 2 s, depending on when the player fires); total aura healing = absorbed damage × 50%, delivered as **linear healing** over the duration.
  - Example: absorb 200 damage over 2 s → the aura heals **Roadhog and nearby allies** for **100** in total.
- **Pain points addressed**: Pain point 4 (Walking Battery effect), pain point 5 (no way to protect teammates / no team utility).
- **What it solves**: Absorbing damage is no longer pure enemy ult charge — it feeds healing back to Roadhog and his allies through an aura.

#### ③ Minor Perk · Blast Round (new, replaces "Here, Piggy Piggy")

- **What changes**: With this perk selected, after Trash Compactor absorbs damage it **no longer fires a scrap bomb automatically** (live: fires one forward automatically after absorbing) — instead the bomb is **stored**. The **first shot** of Roadhog's **next primary attack (two-burst shotgun)** is replaced by this **scrap blast round** (**knockback removed**), and the **second shot** remains a normal shotgun blast.
- **Stored indicator**: While a scrap blast round is stored, Roadhog's **gun glows/highlights**.
- **Retention and cost**: The stored scrap blast round is **kept until you next fire it**; firing it **consumes 1 ammo, the same as a normal primary shot**.
- **Combo use**: This shot can be paired with Left Shift Chain Hook — land the hook, then follow up with the blast round for a **one-shot combo**.
- **Numbers**: **Reuses Trash Compactor's values.**
- **Pain points addressed**: Pain point 2.
- **What it solves**: Turns the live "auto-fire after absorbing, often misses" bomb into a stored shot the player fires with their crosshair — better accuracy and control, plus a "hook → blast round" kill combo.

#### ④ Major Perk · Rock Climber (new, replaces "Toxic Exhaust")

- **Trigger**: With this perk equipped, Chain Hook must **hit a wall** and the player must **hold Left Shift the whole time** — then Roadhog moves toward the hook's impact point.
- **Movement mechanic**: Reuses Widowmaker's Grappling Hook movement; the **range reuses Chain Hook's 20 m**; **movement speed is 15 m/s**.
- **Max pull time**: 20 m ÷ 15 m/s ≈ **1.33 s** (derived: time to cover the full 20 m range).
- **Cooldown progression**: **Only while moving**, Shift's cooldown progresses **50%** faster.
- **Cancelling**: **Releasing Shift** mid-pull aborts the movement (same as Widowmaker's Grappling Hook — release to stop).
- **Priority**: Chain Hook **hitting an enemy does not trigger the pull** — hitting an enemy has the highest priority.
- **Interaction with the ultimate**: The hook thrown by Whole Hog **does not count** as a movement trigger for this perk.
- **Pain points addressed**: Pain point 1 (no mobility, paying a toll to get into position), pain point 5 (cannot take position or create space).
- **What it solves**: Gives Roadhog his own mobility route — hook walls to get around, climb to high ground, flank.

#### ⑤ What Stays Unchanged

- Scrap Gun (primary), Chain Hook base (Left Shift), Take a Breather (E), minor perk "Scrap Hook", major perk "Hogdrogen Exposure" all keep their 2026-12-18 values and mechanics.

### 5.3 Combos and Number Checks

- **Sample combo**: Q throws hook → hits and links the enemy (within 20 m, no movement abilities) → Whole Hog deals damage and knocks back according to the rules; E (Take a Breather) / Right-click (Trash Compactor) can be woven in without breaking the chain. (To be calculated)
- **Blast Round combo**: absorb damage with Trash Compactor to store a scrap blast round → land Chain Hook → first shot of the primary attack fires the scrap blast round (knockback removed), second shot is a normal shotgun blast, for a one-shot combo. (Values reuse Trash Compactor; to be calculated)
- Kill threshold / time-to-kill (TTK): (To be filled in)
- Cooldown loop: (To be filled in)
- Comparison with live: (To be filled in)

### 5.4 Numbers Still to Be Decided (Design Details to Fill In)

- [ ] Duration of the link (until Whole Hog ends, or is there a separate cap?)
- [ ] What breaks the chain (cleanse, CC immunity, target death, exceeding 20 m?)
- [ ] What decides the left/right knockback direction once the chain goes taut
- [ ] For "Rock Climber", does "50% faster cooldown progression" mean cooldown recovery ×1.5 while moving, or scaling down the remaining cooldown
- [ ] How "Rock Climber"'s pull is interrupted by crowd control / death mid-move
- [ ] The hook detection window and hit priority after Whole Hog is activated

---

## 6. AI Skill Demos

> Screenshots go in `images/demo/`, named `demo-<skill>-<number>.png|gif|mp4`; see [images/README.md](images/README.md) for conventions. For the full kit comparison, see [5.0](#50-kit-comparison-live--reworked).

| Skill | Demo | What it shows |
| --- | --- | --- |
| Whole Hog (Q) · Rework concept | ![Whole Hog rework concept](images/demo/demo-whole-hog-01.webp) | Ultimate throws the hook first: a hooked enemy becomes linked to Roadhog (green ring in the image), then Whole Hog opens fire |
| Whole Hog (Q) · Video demo | [▶ Watch the demo video (mp4, ~4 s)](images/demo/demo-whole-hog-02.mp4) | Hook lands, Whole Hog opens fire and burns/knocks back nearby enemies |
| Trash Compactor (Right-click) · Rework concept | ![Trash Compactor rework concept](images/demo/demo-trash-compactor-01.webp) | Absorbs enemy projectiles; 50% of the damage becomes a healing aura that heals Roadhog and nearby allies during the ability while still compacting a scrap bomb |
| Major perk · Rock Climber · Rework concept | ![Rock Climber concept: Chain Hook hits a high wall](images/demo/demo-rock-climber-01.webp) ![Rock Climber concept: Chain Hook hits a wall, ready to pull](images/demo/demo-rock-climber-02.webp) | Chain Hook hits a wall (green marker in the image) while holding Shift the whole time: Roadhog pulls toward the impact point at 15 m/s (up to 20 m, ~1.33 s); only while moving does Shift's cooldown progress 50% faster; releasing Shift stops the pull; hitting an enemy does not trigger the pull |

---

## 7. Balance Risks and Alternatives

### 7.1 Could Be Too Strong
(To be filled in — e.g., "Is the ultimate's opening hook + link (no movement abilities) + Whole Hog knockback too oppressive?")

### 7.2 Could Be Too Weak
(To be filled in — e.g., "Enemies are capped at 20 m but get pushed further away until the chain goes taut — does that hold anyone in practice?")

### 7.3 Alternative Designs
(To be filled in)

---

## 8. Changelog

| Date | What changed |
| --- | --- |
| 2026-12-19 | Created the Roadhog document skeleton; added live kit data for patch 2026-12-18 |
| 2026-12-19 | Organized Sections 1 ("How I Understand Roadhog") and 3 ("Pain Points") from the author's draft |
| 2026-12-19 | Added the rework direction: Section 4 goals, Section 5 proposal (with kit comparison), Section 6 demo placeholders, and uploaded two kit screenshots |
| 2026-12-20 | Added Whole Hog concept image, ultimate demo video (~4 s) and in-game ability panel screenshot; completed live Whole Hog data |
| 2026-12-20 | Added Trash Compactor (Right-click) rework concept image |
| 2026-12-20 | Repo scoped to Roadhog only: docs/data/images moved to repo root, multi-hero template removed; added English README.en.md |
| 2026-12-20 | Hero and ability names aligned with the official Simplified Chinese localization (渣客女王, 命令怒吼); repo renamed to "守望先锋英雄重做计划-路霸" |
| 2026-12-20 | Added two concept images for the major perk "Rock Climber" (Chain Hook hits a wall → hold to pull in) |
| 2026-12-20 | Added cover image; revised Whole Hog per the author's latest spec: 20 m link (similar to Mauga's ultimate), no movement abilities for the linked enemy, Chain Hook locked only on a successful link; E / Right-click no longer break the chain; added ultimate hook stats (range 20 m, damage 25) and Chain Hook range/damage |
| 2026-12-20 | Refined Right-click "Trash Compactor": keeps the live mechanic; 50% of absorbed damage becomes a healing aura that continuously heals nearby allies (reusing "Hogdrogen Exposure"), lasts 0–2 s with linear healing (e.g. absorb 200 → heal 100) |
| 2026-12-20 | Refined minor perk "Blast Round": no longer auto-fires after absorbing — the bomb is stored (gun highlights); the first shot of the next primary attack becomes the scrap blast round (knockback removed), the second shot stays a normal shotgun blast; combos with Chain Hook for a one-shot; values reuse Trash Compactor |
| 2026-12-20 | Per author corrections: Trash Compactor's healing aura now heals Roadhog and allies, radius reuses "Hogdrogen Exposure"; Blast Round is kept until next fired and costs 1 ammo; refined "Rock Climber" (hit a wall + hold Shift the whole time, reuses Widowmaker's Grappling Hook, 20 m / 15 m/s, max ~1.33 s, cooldown +50% only while moving, enemy hits take priority, the ultimate's hook does not count) |

---

## 9. Sources

- Official patch notes and data sources: [sources.md](sources.md) (Chinese; links are language-independent)

---

## 10. Disclaimer and License

- **Unofficial fan project**: This repository is not affiliated with Blizzard Entertainment; all opinions are the author's own. Overwatch and all related characters, images, and trademarks are the property of Blizzard Entertainment.
- **Original content license**: Original text, rework concepts, and demo assets in this repo are licensed under CC BY-NC-SA 4.0 (Attribution-NonCommercial-ShareAlike), no commercial use. (Pending final confirmation by the author)

---

## Writing Checklist (Delete This Section When Done)

- [x] Section 1: why I love this hero and the core gameplay loop
- [x] Section 3: at least 3 pain points, each with symptoms + causes
- [ ] Section 3.2: pain points for opponents facing Roadhog (optional)
- [x] Section 4: rework goals and principles
- [x] Section 5: change summary + ability-by-ability details
- [ ] Sections 5.3 / 5.4: number checks and pending numbers
- [x] Section 6: demo images/video for Whole Hog, Trash Compactor, and Rock Climber
- [ ] Section 7: put on the "balance team" hat and poke holes in your own plan
- [ ] Fill in or remove the "to verify" rows in the live data table
- [ ] Keep `README.en.md` in sync after the Chinese version is finalized