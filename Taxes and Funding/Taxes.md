**Taxes** are the idea that [[Citizen|Citizens]] must pay a sum of Diamonds to the [[Government]] where they are put into the [[Treasure]]. The Diamonds in the [[Treasure]] are then used to fund [[Assignments#Public Assignments|Public Assignments]] which work to better all or a majority of [[Citizen|Citizens]].

---
## Tax Period
Every 10 Minecraft days, if a [[Citizen]] has played for a sum of more than 10 real minutes--not including time AFKing--they are [[Citizen#Requirement to Pay Taxes and Fines|required to pay their taxes]] within a 1 Minecraft day period of when they are next on the [[World]] or not AFK.
AFKing is defined as not speaking, moving or involving with the [[World]]. 
The taxpayer, [[Citizen]], must following the proper [[#Taxpaying Process]].

---
## Taxpaying Process
A [[Citizen]] will receive a signed book which explains how much they owe in **Taxes** in their [[Property Owner#Mailbox Construction and Placement|mailbox]]. They must deliver the signed tax book and the required amount of Diamonds to a *Public Tax Mailbox* within the [[#Tax Period|tax period deadline]]. Tax books should be discarded via destruction (cactus, lava, fire) when they are completed or stored in a vault.

Taking Diamonds or signed tax books from a *Public Tax Mailbox* for personal use (not moving the tax money to the [[Treasure]]) is considered a [[Crime]].

A *Public Tax Mailbox* is a [[Property Owner#Mailbox Construction and Placement|mailbox]] which follows all [[Property Owner#Mailbox Construction and Placement|Mailbox Construction and Placement]] rules but is located in [[Property#Public Property|Public Property]] and owned by the [[Government]] for use in collecting **Taxes**.

**Taxes** aren't due on time (within the [[#Tax Period|tax period deadline]]) if the [[Citizen]] who pays the **Taxes** is [[Crime#Imprisonment|Imprisoned]]. Instead, the **Taxes** are due 15 days after they leave [[Crime#Imprisonment|prison]].

---
## Tax Exemptions
A tax exemption is when a [[Citizen]] doesn't have to pay their taxes, pays a reduced rate or may pay at a later date.
#### New Citizen Exemption
A [[Citizen]] is exempt from their first [[#Tax Period]] starting when they have established and/or have had access to their [[Citizen#Right to Be Issued a Primary Residence|primary residence]] at least once and ending at the end of the current [[#Tax Period]].
#### Inactivity Exemption
A [[Citizen]] is exempt from completing their [[Taxes]] if they have not joined the game for any amount of time for a consecutive 5 [[Taxes#Tax Period|Tax Periods]]. Late [[Crime#Fine|Fines]] and other [[Crime#Fine|Fines]] are still applicable.
#### Consecutive Participant Exemption
A [[Citizen]] may be given up to a 25% tax reduction where 5% reduction is applied for every consecutive [[#Tax Period]] the [[Citizen]] has paid their taxes without error subject to the decision of the [[Elected Officials#Elected Official|Elected Official]] as long as the decision is only made out of strictly [[Government|Governmental]] analysis and not a form of personal retaliation.
#### Finances Exemption
If a [[Citizen]] doesn't have enough currency to pay their **Taxes** they may be exempted from paying their **Taxes** once every 10 [[#Tax Period|Tax Periods]] by any [[Elected Officials#Elected Officials|Elected Officials]] not including themself. If they have already been exempted this period their **Taxes** may be postponed by 1 period without a late [[Crime#Fine|Fine]] once every 10 [[#Tax Period|Tax Periods]].
#### Poverty Exemption
If a [[Citizen]] lives in a [[Government#Request for or Issuing of a Primary Residence|Government issued primary residence]], owns no [[Property]] and doesn't have enough currency to pay their **Taxes** they may be exempted from paying their **Taxes**. Instead, all currency they have shall be taken in-place. Or a [[Contracts|Contract]] may be arranged to best support the [[Citizen]] to get off their feet given that some product to society is resulted from the [[Citizen]] such as assisting in providing food for the [[Government]] or providing basic materials instead of currency. 

---
## Tax Calculation Process
To calculate **Taxes** a [[Citizen]] should:
1. Compute the [[Property#Property Metric|Property Metric]] for all [[Property|Properties]] they own. 
2. Apply [[#Implicit Tax Incentives]] to the [[Property#Property Metric|Property Metrics]]. 
3. Calculate the [[#Default Tax Amount]].
4. Apply the [[#Circumstantial Tax Value]] to their [[#Default Tax Amount]].
5. If there are any [[#Tax Exemptions]] they should be applied before [[Crime#Tax Increase|Tax Increases]].
6. If there are any [[Crime#Tax Increase|Tax Increases]] they should be applied before [[#Rule of Rest]]
7. If the [[#Rule of Rest]] applies for this period, it should be applied after everything else. 

What this means is that:
- Taxes mainly get larger as the size of a [[Citizen]]'s [[Property#Private Property|Private Property]], [[Property#Shared Private Property|Shared Private Property]] or [[Property#Owned Property|Owned Property]] gets larger *without considering height*.
- [[Elected Officials]] can *partially* control how much money you pay in [[Taxes]].
- Destroying your ([[Property Owner]]'s) [[Property]] can result in increases in taxes and pricing. *Even though you own the property*; you are buying a sub-lease from the [[Government]].
- Buying [[Property]] in certain areas is less expensive or more expensive.
- [[Citizen|Citizens]] with no [[Property]] owe less taxes than those with [[Property#Large Property|Large Property]] but owe more than those with [[Property#Small Property|Small Property]]. 

---
## Default Tax Amount
The **Default Tax Amount** is the amount of **Taxes** that is paid by default.

If a **Default Tax Amount** comes out with more than 2 decimals, it should be rounded to 2 decimal places.
#### For Citizens who are *not* Property Owners
[[Citizen|Citizens]] who are not [[Property Owner|Property Owners]] owe the [[Government]] a tax of 2 Diamonds for every 27 stacks of items they own in storage containers (not including shulker boxes and ender chests). A stack is defined as a Minecraft item slot which contains something.
> [!math]
> $$ \begin{align*}
>  & \text{Let } m \text{ be the amount of item stacks a player stores in containers at their Primary Residence.} \\
> \\
> & \text{Let } d = \lfloor \frac{m}{27} \rfloor * 2 \text{ be the final, default tax amount a Citizen owes.} \\
> \end{align*} $$

If a [[Citizen]] is not a [[Property Owner]] and also doesn't own at least 27 stacks of items in storage containers (not including shulker boxes and ender chests) they owe a value starting at  2 Diamonds, and growing by 1 more Diamond for every tax period they do not possess items that they are active. 
> [!Math]
> $$ \begin{align*} 
> & \text{Let } t \text{ be the amount of Tax Periods passed that the user has been active in while not possessing} \\
> & \text{any items and residing in a homeless shelter.} \\
> \\
> & \text{Let } d = t + 1 \text{ be the final, default tax amount a Citizen owes.}
> \end{align*}
> $$
#### For Citizens who are Property Owners
The equation below describes how to tax [[Citizen|Citizens]] with different types of [[Property|Properties]]. 
Generally speaking:
- [[Property#Private Property|Private Property]] [[Property Owner|Owners]] owe the default tax value
- [[Property#Shared Private Property|Shared Private Property]] [[Property Owner|Owners]] owe extra tax based on the number of members who have resided (slept, stored, or used as their [[Government#Request for or Issuing of a Primary Residence|primary residence]]) in their [[Property#Shared Private Property|Shared Private Property]] during this [[Taxes#Tax Period|Tax Period]].
- [[Property#Owned Property|Owned Property]] [[Property Owner|Owners]] owe 130% the taxes of a [[Property#Private Property|Private Property]] [[Property Owner|Owner]]. 
> [!math]
> $$
> \begin{align*}
> & \text{Let } P = [p_1, p_2, ..., p_n] \text{ be a list which represents each property metric a Citizen owns} \\
> & \text{where incentives have already been applied.} \\
> \\
> & \text{Let } R = [r_1, r_2, ..., r_n] \text{ be a list which represents the number of residents which have resided in} \\ 
> & \text{each Shared Private Property a Citizen owns this Tax Period.} \\
> & \text{If a Property isn't a Shared Private Property, the value of r should be a default value, 0.} \\
> \\
> & \text{Let }f(p, r) = \begin{cases}
> 	\frac{p}{200}, & \text{if Property is a Private Property} \\
> 	\frac{p}{200} * (1 + \frac{r - 1}{10}), & \text{if Property is a Shared Private Property} \\
> 	\frac{p}{100}, & \text{if Property is an Owned Property} \\
> \end{cases} \\
> & \text{describe the operation to be performed on a Citizen's Property} \\
> & \text{based on what kind of Property the particular property the Citizen owns is.} \\
> \\
> & \text{Let } d = \sum_{i}f(P_i, R_i) \text{ be the default tax amount a Citizen owes.}
> \end{align*}
> $$

---
## Circumstantial Tax Value
The **Circumstantial Tax Value** is a value which modifies the [[#Default Tax Amount]] after all calculations. The **Circumstantial Tax Value** starts at 0.00 and can be [[Elected Officials#Adjust the Circumstantial Tax Value|adjusted by elected officials]] in increments of 0.05 per [[Elected Officials#Elected Official|Elected Official]]. The **Circumstantial Tax Value** is calculated via the equation below. The **Circumstantial Tax Value** cannot go below -0.75 and cannot exceed 3. Attempts to do so will result in no change.
> [!math]
> $$ \begin{align*} 
> & \text{Let } c \text{ be the Circumstantial Tax Value} \\
> & \text{Let } d \text{ be the Default Tax Amount} \\
> \\
> & \text{Let } t = (c + 1) * d \text{ be the total tax amount} 
> \end{align*} $$

---
## Implicit Tax Incentives
**Implicit Tax Incentives** are motives to build or not build in certain [[Landarea]] by increasing or decreasing taxes in said [[Landarea]].

**Implicit Tax Incentives** may also be referred to as Incentives or Incentives Programs.

If a [[Property#Property Metric|Property Metric]] with all applicable incentives applied comes out with more than 2 decimals, it should be rounded to 2 decimal places.

All increases and decreases are added together before being applied to the [[Property#Property Metric|Property Metric]] of the [[Property]]. The formula below describes how to compute incentives.
> [!math]
> $$ \begin{align*}
> & \text{Let } x \text{ be the Property Metric of any given Property.} \\
> & \text{Let } U \text{ be a multiset containing 1 and all applicable incentive values.} \\
> \\
> & \text{Let } p = x * (1 + (\sum_{i} U_i)) \text{ be the Property Metric with all applicable incentives applied.}
> \end{align*} $$

---
#### City Streets Incentive
The **City Streets Incentive** aims to allow a [[City]] to have sprawling streets without worry of excessive taxation.

A piece of [[Land]] which is part of a [[City]] as a 

---
#### City Participation Incentive
The **City Participation Incentive** aims to allow **Taxes** on [[City]] [[Land]] to only be collected for active [[Citizen|Citizens]] [[Land]] within the [[City]].

[[Land]] within a [[City]] which is owned by a [[Property Co-Owner]] which was not active in the current [[Taxes#Tax Period|Tax Period]] are negated from **Taxes**. Additionally, unowned [[Property]] blocks within a [[City]] are negated from **Taxes**.

---
#### Below the Ice Incentive
The **Below the Ice Incentive** aims to incentivize [[Citizen|Citizens]] to build under the ice and disincentivize them from building above the ice.

[[Property]] which does not have ice above, below or inside of it is not considered in this incentive. 
###### For Property Owners Under the Ice
[[Property Owner|Property Owners]] who own [[Property]] *under the ice* get a 30% reduction in **Taxes**. 
*Under the ice* is defined as [[Property]] which is underneath the ice in a glacier biome, not underground and leaves an at least 1 block gap between the ice and the property ([[Terminology Around Coordinates|Y]]61 inclusive).
[[Property|Properties]] with larger (95% or more [[Property#Property Volumetric|volumetric]]) portions *above the ice* are not considered *under the ice*.
$$ u \cup \{-0.3\} $$
###### For Property Owners On or Above the Ice
[[Property Owner|Property Owners]] who own [[Property]] *above the ice* get a 30% increase in **Taxes**.
*Above the ice* is defined as [[Property]] which is above the ice ([[Terminology Around Coordinates|Y]]64 inclusive) which at least 1 block of sits anywhere above the ice in a glacier biome.
[[Property|Properties]] with larger (95% or more [[Property#Property Volumetric|volumetric]]) portions *under the ice* are not considered *above the ice*.
$$ u \cup \{0.3\} $$
###### For Property Owners who Puncture the Ice
[[Property Owner|Property Owners]] who own [[Property]] *puncturing the ice* get a 15% increase in **Taxes**.
*Puncturing the ice* is defined as [[Property]] which is at least partially in the ice ([[Terminology Around Coordinates|Y]]62 - 63 inclusive) inside of a glacier biome.
$$ u \cup \{0.15\} $$
---
#### Private Property over Owned Property Incentive
The **Private Property over Owned Property Incentive** aims to incentivize [[Citizen|Citizens]] to build within [[Land#Hard Land|Hard Land]]. 

[[Property#Owned Property|Owned Property]] gets a 30% increase in **Taxes**. 
$$ u \cup \{0.30\} $$
## Rule of Rest
Each time sleep is agreed upon and sleep is executed in the [[World]] an accruing 5% reduction in final **Taxes** paid is awarded for all [[Citizen|Citizens]]. For each [[#Tax Period]], the reduction is calculated as ⌄
> [!math]
> $$ \begin{align*} 
> & \text{Let } t \text{ be the total tax amount} \\
> & \text{Let } s \text{ be the number of days slept during this Tax Period} \\ 
> & \\
> & \text{Let } f = \lceil t * (1 - (0.05 * s)) \rceil \text{ be the final tax amount}
> \end{align*} $$